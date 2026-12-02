# Xray VLESS 模板（已脱敏）

一份可直接跑的 Xray 服务端模板。两个入站共享同一个 UUID：

| 入站 | 端口 | 传输 | 用途 |
|---|---|---|---|
| `vless-reality-in` | **443** | VLESS + REALITY (tcp)，flow `xtls-rprx-vision` | **主用**，直连，无需域名/证书 |
| `vless-xhttp-in` | 2002（仅 127.0.0.1） | VLESS + XHTTP，path `/xh`，mode `auto` | **备用**，需前置反代（Caddy/Nginx）套 TLS，通常经 CDN |

> **为什么没有 WebSocket**：Xray 官方已把 WebSocket 传输标注为 DANGER，理由是 `ALPN = http/1.1`
> 是显著的流量特征，明确建议迁移到 XHTTP。本模板直接不提供 WS。

---

## 0. 两条链路怎么走

```
【A 主用 —— REALITY 直连】
客户端 --(地址=服务器IP, SNI=伪装域名)--> 服务器:443 / xray REALITY
                                          +- 认证失败/非代理流量 -> 原样转发给 dest

【B 备用 —— XHTTP 经 CDN】
客户端 --> CDN 边缘(443) --> 回源 服务器:8443 --> Caddy/Nginx 终结 TLS
                                                +- /xh* -> 127.0.0.1:2002 (明文) -> xray
```

**两条链路的客户端都走标准 443 端口**，符合正常 HTTPS 特征。

### 为什么 REALITY 必须自己独占 443

REALITY 的 `realitySettings.dest` 是**单值**，它同时决定两件事：

1. REALITY 客户端握手时，xray 从 `dest` 拿证书回给客户端（客户端用 `publicKey` 校验）
2. 非认证流量（CDN 回源、扫描器）被**原样转发**给 `dest`

| `dest` 指向 | REALITY 客户端 | CDN 回源 |
|---|---|---|
| 真实大站（`www.microsoft.com:443`） | 正常，拿到该站证书 | 拿到该站证书 -> CDN 报 **526** |
| 本地反代 | 本地没有该 SNI 的证书 -> 认证失败、客户端报 `tls: internal error` | 正常，拿到自己的证书 |

**两者不可兼得。** 所以：

- **有 CDN 回源需求** -> 让 CDN 回源到**反代自己的独立端口**（本模板用 8443），
  REALITY 的 `dest` 保持指向真实大站，两者互不干扰。
- **没有 CDN 回源需求** -> `dest` 才可以指向本地反代，此时可用 `xver: 1` 让 xray
  给反代发 PROXY protocol 头来保留真实 IP。

### CDN 回源端口怎么改（Cloudflare）

CDN 默认用**访问端口**回源。要让它回源到反代的 8443，用 Origin Rules 改写目标端口
（免费套餐即可用）：

```
Rules -> Overview -> Create rule -> Origin Rule
  匹配:  Hostname equals <CDN 接入域名>
  动作:  Destination port -> Rewrite to -> 8443
```

改完客户端配置不用动，仍是 `<域名>:443`。

> **不要把 CDN 接入域名写进 `serverNames`。** 它是给 `dest` 用的白名单，
> 写进去会让回源流量被当代理流量处理，整条链路断。

本仓库**不含任何真实凭证**，`config.json` 里全是占位符，直接跑连不上，必须先填。

---

## 1. 需要替换的占位符

| 占位符 | 出现在 | 怎么生成 / 填什么 |
|---|---|---|
| `PUT-YOUR-UUID-HERE-0000-0000-000000000000` | 两个入站的 `clients[].id` | `xray uuid`（或 `cat /proc/sys/kernel/random/uuid`） |
| `PUT_YOUR_REALITY_PRIVATE_KEY_HERE` | `realitySettings.privateKey` | `xray x25519`，**填 privateKey**；publicKey 给客户端 |
| `PUT_SHORT_ID` | `realitySettings.shortIds` | 1–8 位十六进制，如 `16`、`a1b2c3d4`；可填多个 |
| `PUT_DEST_DOMAIN` | `realitySettings.dest` / `serverNames` | 一个支持 TLS1.3 + H2 的境外大站，如 `www.microsoft.com` |

两处 UUID 必须**完全一致**，否则换协议就连不上。

> ⚠️ REALITY 的 `dest` 必须和客户端 `serverName` 完全一致。不一致时服务端不报错，
> 而是把连接当未认证流量转发到 `dest`，客户端表现为**握手卡死十几秒然后超时**——踩得最多的坑。

> ⚠️ `serverNames` **不支持通配符**。如果还要接 CDN 回源（见下节），必须把 CDN 那边的域名
> 逐个写进 `serverNames`，漏一个就是那条 CDN 链路整条握手失败。

---

## 2. 跑起来

```bash
mkdir -p ~/xray && cd ~/xray
# 放好 docker-compose.yml 和 config.json
docker compose up -d
docker compose logs -f        # 看到 Xray started 即可
```

改配置后先生效校验，再重启：

```bash
docker compose exec xray xray run -test -c /etc/xray/config.json
docker compose restart xray
```

`-test` 通过再重启，否则容器起不来，所有走这台机器的流量当场断。

> **填完占位符之前 `-test` 必然失败**，报 `invalid "privateKey": PUT_YOUR_REALITY_PRIVATE_KEY_HERE`。
> 这是正常的——占位符不是合法的密钥。填好真实的 `privateKey` / UUID 之后才会通过。

---

## 3. 端口与防火墙

- `443` 是 REALITY 直连端口，必须**公网可达**。
- `2002` 只监听 `127.0.0.1`（`config.json` 里的 `listen` 已写死；compose 用的是 host 网络，
  没有 ports 映射这一层保护），是给前置反代回源用的，**不要直接暴露公网**
  （XHTTP 入站是明文无 TLS，裸奔等于自杀）。
- `8443` 由前置反代监听，**仅供 CDN 回源**。

> **切到 host 网络前必须先收紧 `listen`。** bridge 模式下 compose 的
> `ports: "127.0.0.1:2002:2002"` 是唯一的公网隔离；改 host 后这层直接消失，
> `config.json` 里写 `"listen": "0.0.0.0"` 就等于把明文协议端口裸奔到公网。
> 迁移后必须验：`timeout 5 bash -c 'echo > /dev/tcp/<公网IP>/2002'` 应当失败。
- 云厂商安全组 + 本机防火墙两处都要放行对应端口。

---

## 4. 前置反代（XHTTP 才需要）

XHTTP 入站本身不带 TLS，要靠 Caddy / Nginx 终止 TLS 再转发到 `127.0.0.1:2002`。

Caddy 示例（同时保留一个默认回落，避免直接暴露成反代空壳）：

```caddy
{
    email you@example.com
    # 证书走 DNS-01 时，80 端口不需要开
    auto_https disable_redirects
}

(tls_config) {
    tls {
        dns cloudflare {env.CF_API_TOKEN}
    }
}

# 泛域名块：让 Caddy 用 DNS-01 一次性签 *.example.com
*.example.com {
    import tls_config
}

https://node.example.com {
    import tls_config
    encode zstd gzip

    reverse_proxy /xh* http://127.0.0.1:2002 {
        header_up Host {host}
    }

    # 默认回落：伪装成外部站点，别让根路径暴露"这里只有个代理"
    reverse_proxy https://example.com {
        header_up Host example.com
        transport http {
            tls_server_name example.com
        }
    }
}
```

注意：

- **Cloudflare Token 不要写进 Caddyfile**。用 `{env.CF_API_TOKEN}` 引用，配 `.env` +
  compose 的 `env_file`。写死在文件里等于把 DNS 编辑权限明文落盘。
- 如果 Caddy 前面还有一层 L4 分流（caddy-l4 / Nginx Stream），
  `trusted_proxies` 必须加上 `127.0.0.1/32`，否则 CF 的真实来源 IP 全部丢失。

---

## 5. 客户端参数对照

**REALITY（主用）**
```
地址: <你的 VPS IP>
端口: 8443
协议: vless
UUID: <你设的 UUID>
flow: xtls-rprx-vision
传输: tcp
security: reality
SNI / serverName: <PUT_DEST_DOMAIN 的值，必须与服务端一致>
fingerprint: chrome
publicKey: <xray x25519 输出的 publicKey，不是私钥>
shortId: <你设的 shortId>
```

**XHTTP（备用，需反代）**
```
地址: <你的域名>   端口: 443   协议: vless   UUID: <同上>
传输: xhttp   path: /xh   mode: auto   TLS: 开
Host: <你的域名>
```

---

## 6. 已知坑

1. **`routing.rules` 里 `ip` 和 `domain` 写在同一条规则中是 AND 关系。**
   模板里的规则 `ip:[geoip:private,geoip:cn]` + `domain:[geosite:cn]` 指向 `blocked`，
   实际只拦截**「解析结果为国内 IP 的 CN 域名」**，不解析的、解析到境外 IP 的 CN 域名都不会被拦。
   想让国内一律不出站，必须拆成两条独立规则。
2. **REALITY 监听非 443 端口会增加被 GFW 盯上的概率**，Xray 自己启动日志就会警告。
   8443 能用，但 443 更稳（需要先停掉占用 443 的服务，或做 L4 分流）。
3. **回落目标不要指向 CDN 后面的站。** Xray 官方文档明确警告：`dest` 指向 Cloudflare 这类
   共享 CDN，你的服务器会变成那个 CDN 的端口转发器，被扫描后滥用、吃流量、招投诉。
   选一个从 VPS 能直连、支持 TLS1.3+H2 的站。
4. **改 `dest` 域名后一定要同步改客户端 `serverName`**，两边不一致必然连不上。
5. **`decryption: "none"`** 是 VLESS 正常写法，不是加密没开。
6. **`logging` 只留 warning**，排查问题时临时改 `info` / `debug`，别长期 debug 跑。
7. **重启 xray 会打断你自己的 SSH**（如果你的 SSH 走这台机器的代理）。
   `docker compose up -d` 返回 `Connection closed by remote host` 是预期行为，重连后验证即可，
   不要因为非零退出码重跑一遍。

---

## 7. 安全提醒

- 本仓库是脱敏模板，**永远不会**包含真实 UUID / 私钥 / 域名。
- 你自己的真实配置（含 `privateKey`、`id`）**不要提交到任何公开仓库**。
- VPS 上建议开 fail2ban + 关掉密码登录，只留密钥。代理机常年被扫，
  裸 SSH 密码登录几天就是几万次爆破。
