# ddns-lite

轻量级 DDNS 守护脚本：基于 [wm-ddns](https://github.com/mapleincode/ddns) 轮询 DNSPod 解析记录，每 60 秒检测一次本地公网 IP，发现变化即自动更新指定记录，适合家庭宽带等动态 IP 场景。

## 工作方式

- 启动时按配置的 `record`（支持单个字符串或数组）查询 DNSPod 记录；
- 循环调用 `record.ddnsAsync()`，将记录值更新为当前公网 IP，并打印是否变更；
- 查询全部失败时 60 秒后退出（交由 pm2 等进程管理器拉起）；部分失败时 30 分钟后自动退出重启。

## 部署 / 启动

```bash
npm install

# 复制配置模板（config.json 未被 git 跟踪）
cp config.example.json config.json
# 编辑 config.json，填入真实值

node index.js
# 或常驻运行
pm2 start index.js --name ddns-lite
```

## 必需的配置步骤

`config.json` 字段说明（模板见 `config.example.json`）：

| 字段 | 说明 |
| --- | --- |
| `domain` | 主域名，如 `example.com` |
| `record` | 要 DDNS 的子域名记录名，字符串或数组，如 `["home", "nas"]` |
| `loginId` / `loginToken` | DNSPod API Token 的 id 与 token（推荐鉴权方式） |
| `email` / `password` | 旧版账户密码鉴权，已不推荐，可省略 |

## 安全注意事项

- `config.json` 含凭据，已被 .gitignore 忽略，**严禁提交真实 token / 密码**；模板中只放占位值。
- 推荐使用 DNSPod API Token（loginId + loginToken）而非账户密码；token 仅在申请成功时显示一次，妥善保管。
- 依赖的 wm-ddns 已对请求日志中的 `login_token` 脱敏，请勿在脚本中额外打印凭据。
- 本脚本只调用 DNSPod HTTPS API，不需要对外监听任何端口。