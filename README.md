# ZviewerRelease · 组件库

ZViewer 桌面端的可选组件，长期放本分支；`main` 是发版产物，每次发版整体替换。

| 文件 | 用途 |
| --- | --- |
| `cloudflared-windows-amd64.exe` | Cloudflare Tunnel（一键隧道） |
| `easytier-windows-x86_64-v2.6.4.zip` | EasyTier 虚拟组网 |
| `frp_0.71.1_windows_amd64.zip` | FRP 客户端（`frps` 自备） |
| `LICENSE-EasyTier.txt` | EasyTier 的 LGPL-3.0 许可证 |
| `components.json` | 版本、大小与 SHA-256 清单 |

下载走 api/v5（`raw.gitcode.com` 对非预览文件一律 403）：

```
https://api.gitcode.com/api/v5/repos/Zero-wyc/ZviewerRelease/raw/<文件名>?ref=components
```

升级：换文件 → 同步改 `components.json` 与 `desktop/controller/components.go` 的版本、文件名 → 推送本分支。
