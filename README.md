# Xray VLESS 模板（已脱敏）

一份可直接跑的 Xray 服务端模板，三种入站共存、共用同一个 UUID：

| 入站 | 端口 | 传输 | 用途 |
|---|---|---|---|
| `vless-reality-in` | 8443 | VLESS + REALITY (tcp)，flow `xtls-rprx-vision` | 主用，直连，无需域名/证书 |
| `vless-ws-in` | 2001 | VLESS + WebSocket，path `/ws-path` | 备用，需前置反代（Caddy/Nginx）套 TLS |
| `vless-xhttp-in` | 2002 | VLESS + XHTTP，path `/xh`，mode `auto` | 备用，抗探测较好，同样需前置反代 |

本仓库**不含任何真实凭证**，`config.json` 里全是占位符，直接跑连不上，必须先填。

---

## 1. 需要替换的占位符

| 占位符 | 出现在 | 怎么生成 / 填什么 |
|---|---|---|
| `PUT-YOUR-UUID-HERE-0000-0000-000000000000` | 三个入站的 `clients[].id` | `xray uuid`（或 `cat /proc/sys/kernel/random/uuid`） |
| `PUT_YOUR_REALITY_PRIVATE_KEY_HERE` | `realitySettings.privateKey` | `xray x25519`，**填 privateKey**；publicKey 给客户端 |
| `PUT_SHORT_ID` | `realitySettings.shortIds` | 1–8 位十六进制，如 `16`、`a1b2c3d4`；可填多个 |
| `PUT_DEST_DOMAIN` | `realitySettings.dest` / `serverNames` | 一个支持 TLS1.3 + H2 的境外大站域名，如 `www.microsoft.com` |
| `your-domain.example.com` | `wsSettings.headers.Host` | 你自己的域名（WS 入站用） |

三处 UUID 必须**完全一致**，否则客户端换协议就连不上。

> ⚠️ REALITY 的 `dest` 必须和客户端 `serverName` 完全一致。不一致时服务端不会报错，而是把连接当未认证流量转发到 `dest`，客户端表现为**握手卡死十几秒然后超时**——这是踩得最多的坑。

---

## 2. 跑起来

```bash
mkdir -p ~/xray && cd ~/xray
# 放好 docker-compose.yml 和 config.json
docker compose up -d
docker compose logs -f        # 看到 Xray started 即可
```

配置改了之后**必须重启容器**，`docker compose restart xray`：

```bash
docker compose exec xray xray run -test -c /etc/xray/config.json   # 先验配置
```

`-test` 通过再重启，否则容器会起不来，所有走这台机器的流量当场断。

---

## 3. 端口与防火墙

- `8443` 是 REALITY 直连端口，必须**公网可达**。
- `2001` / `2002` 在 compose 里只绑了 `127.0.0.1`，是给前置反代回源用的，**不要直接暴露公网**（它们是明文无 TLS，裸奔等于自杀）。
- 云厂商安全组 + 本机防火墙两处都要放行对应端口。

## 4. 前置反代（WS / XHTTP 才需要）

WS 和 XHTTP 入站本身不带 TLS，要靠 Caddy / Nginx 终止 TLS 再转发到 `127.0.0.1:2001` / `127.0.0.1:2002`。

Caddy 关键片段：

```caddy
your-domain.example.com {
    handle /ws-path* {
        reverse_proxy 127.0.0.1:2001
    }
    handle /xh* {
        reverse_proxy 127.0.0.1:2002
    }
}
```

注意 `config.json` 里 `wsSettings.headers.Host` 要改成你反代用的那个域名，Xray 会校验。

---

## 5. 客户端参数对照

客户端（v2rayN / v2rayNG / Shadowrocket / sing-box / NekoBox）填这些：

**REALITY**
```
地址: <你的 VPS IP>
端口: 8443
协议: vless
UUID: <你设的 UUID>
flow: xtls-rprx-vision
传输: tcp
security: reality
SNI / serverName: <PUT_DEST_DOMAIN 的值，必须一致>
fingerprint: chrome
publicKey: <xray x25519 输出的 publicKey，不是私钥>
shortId: <你设的 shortId>
```

**WS**
```
地址: <你的域名>   端口: 443   协议: vless   UUID: <同上>
传输: ws   path: /ws-path   TLS: 开   Host: <你的域名>
```

**XHTTP**
```
地址: <你的域名>   端口: 443   协议: vless   UUID: <同上>
传输: xhttp   path: /xh   mode: auto   TLS: 开
```

---

## 6. 已知坑（模板里保留了原样，用之前看清楚）

1. **`routing.rules` 里 `ip` 和 `domain` 写在同一条规则中是 AND 关系。**
   现在的规则 `ip:[geoip:private,geoip:cn]` + `domain:[geosite:cn]` 指向 `blocked`，实际只拦截**「解析结果为国内 IP 的 CN 域名」**，不解析的、解析到境外 IP 的 CN 域名都不会被拦。想让国内一律不出站，必须拆成两条独立规则。
2. **REALITY 监听非 443 端口会增加被 GFW 盯上的概率**，Xray 自己启动日志就会警告。8443 能用，但 443 更稳（需要先停掉占用 443 的服务）。
3. **`sniffing` 开到 `http`+`tls`** 会用掉一点内存，1G 机器够用；再开 `quic` 要留意。
4. **`logging` 只留了 warning**，排查问题时临时改 `info` / `debug`，别长期 debug 跑（磁盘和性能）。
5. **`decryption: "none"`** 是 VLESS 正常写法，不是加密没开。
6. **改 `dest` 域名后一定要同步改客户端 `serverName`**，两边不一致必然连不上。

---

## 7. 安全提醒

- 本仓库是脱敏模板，**永远不会**包含真实 UUID / 私钥 / 域名。
- 你自己的真实配置（含 `privateKey`、`id`）**不要提交到任何公开仓库**，连 private 仓库都建议先看一遍再 push。
- VPS 上建议开 fail2ban + 关掉密码登录，只留密钥。代理机常年被扫，裸 SSH 密码登录几天就一堆爆破。
