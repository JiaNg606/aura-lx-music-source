# aura-lx-music-source（Aura Player 工坊自定义仓库）

本仓库是 Aura Player「工坊 → 自定义仓库」所用的静态索引，发布插件 **洛雪音源桥接**（`lxpro.lx-music-source`，`SOURCE` / `HTTP_JSON`）。

- `registry.json`：仓库索引（Aura 读取的入口）
- `plugins/lxpro.lx-music-source/plugin.json`：插件清单（Schema v1，已通过 Aura-Workshop 官方 `validate_plugin.py` 校验）

## 在 Aura Player 里添加

工坊 → 管理仓库 / 添加自定义仓库，名称随意，URL 填下面任意一条（内容相同，按网络情况选）：

```
https://raw.githubusercontent.com/JiaNg606/aura-lx-music-source/main/registry.json
```

国内网络打不开 raw.githubusercontent.com 时用镜像：

```
https://cdn.jsdelivr.net/gh/JiaNg606/aura-lx-music-source@main/registry.json
https://gh-proxy.org/https://raw.githubusercontent.com/JiaNg606/aura-lx-music-source/main/registry.json
```

刷新仓库后即可看到并安装「洛雪音源桥接」。也可以直接下载 `plugins/lxpro.lx-music-source/plugin.json` 在工坊里本地导入。

## 插件需要配套桥接服务

Aura Player 不执行插件 JS，而洛雪音源是运行时脚本，所以本插件只负责按 Aura 的 `HTTP_JSON` 协议访问你自己运行的 **aura-lx-bridge**（Node.js ≥ 20，零第三方依赖）：

```powershell
node server.cjs scripts import "C:\path\to\allinone-latest.js" --update-url "https://gh-proxy.org/raw.githubusercontent.com/pdone/lx-music-source/main/allinone/latest.js"
node server.cjs serve --token "你的随机令牌"
```

然后在 Aura「设置 → 云端 → 洛雪音源桥接」里填 `baseUrl`（如 `http://192.168.1.10:17878`）和 `token`。

- 支持：搜索（网易云/QQ/酷狗/酷我）、分页、首页、榜单、音频流代理（Range 透传）、脚本导入/启停/检查更新、LX Music `user_api.json` 导入
- 不支持 / 受限：Aura 1.0.3 的 `HTTP_JSON` 不消费歌词；不支持专辑/歌手/歌单浏览；Android 手机不能直接跑桥接服务，需要同局域网的电脑/NAS
- 默认请求 128k 音质（四个平台最稳），可在桥接 `config.json` 调高为 320k/无损并自动逐档降级
- 本仓库不包含任何音源脚本或曲库；请只导入可信来源脚本并遵守当地法律法规与平台条款

桥接服务源码（`aura-lx-bridge-1.0.0.zip`）、完整交付包（含文档与验证记录）见作者的本地交付物，后续可上传到本仓库 Releases。

## 许可

MIT（见 `LICENSE`）。
