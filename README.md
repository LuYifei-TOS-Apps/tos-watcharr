# Watcharr for TOS

Watcharr tracks films and TV shows you have watched or want to watch. Install the package for your NAS architecture on TOS 7 with Docker Engine. Open Watcharr from the desktop or visit `http://<NAS IP>:19191` on a trusted network. Create the first administrator, then search for a title to add to your list. Review the sign-up setting under server administration if you want to limit account creation. Search and artwork for films and TV shows use TMDB.

Settings, account records, watchlists, cached media details and logs are kept under the TOS application data folder mounted at `/data` in Watcharr. Stop Watcharr before backing up the folder and keep backups private. A one-time setup service creates the application directory for UID/GID 1000. Use HTTPS through a trusted reverse proxy for remote access.

[Upstream documentation](https://watcharr.app/docs/category/installation) · [Upstream GPL-3.0 license](https://github.com/sbondCo/Watcharr/blob/v4.4.0/LICENSE) · [Privacy policy](PRIVACY.md)

## TOS 使用说明

Watcharr 用于记录电影和剧集的观看进度、评分和片单。请在安装了 Docker Engine 的 TOS 7 上选择对应架构的安装包。从 TOS 桌面启动应用，或在可信网络访问 `http://<NAS IP>:19191`。首次进入后创建管理员，然后搜索影片加入片单。若需限制用户自行注册，请在服务器管理中检查注册设置。影视搜索与封面通过 TMDB 获取。

设置、账号、片单、元数据缓存和日志都存放于容器中挂载至 `/data` 的 TOS 应用数据目录。备份前先停止 Watcharr。外网访问请经可信的 HTTPS 反向代理。

[隐私政策](PRIVACY.md)
