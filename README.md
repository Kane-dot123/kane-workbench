# 写给 Kane 的话

本项目以独立的 Render Web Service 运行。朋友从首页写信并上传合照，站长从同一网址的 `/?inbox` 登录收件箱。

## 用 Render Blueprint 发布

1. 在 [Neon](https://console.neon.tech/) 创建一个专用的免费 PostgreSQL 项目。优先选择 AWS 新加坡。在项目首页点 **Connect**，复制带 SSL 参数的 PostgreSQL 连接字符串。
2. 把本目录文件上传到一个新的 GitHub 仓库根目录。私信、照片、数据库连接地址和密码都无需上传。
3. 在 [Render 控制台](https://dashboard.render.com/) 选择 **New → Blueprint**，连接该仓库。按提示把 Neon 连接字符串填入 `DATABASE_URL`，提交并等待服务变为 **Live**。
4. 从新服务页面复制实际生成的 `https://...onrender.com` 地址。朋友使用这个地址，你在末尾加 `/?inbox`。用户名是 `kane`，密码在该服务的 **Environment → KANE_PASSWORD** 中查看。

免费 Web Service 空闲后会休眠，下一位访客访问时可能要等约一分钟。信件与照片保存在 Neon，服务重启或重新部署后仍可读取。

## 发布后检查

用国内手机流量打开地址，发一封带照片的测试信。在收件箱确认可以读取信件和原图，再用无痕窗口打开同一张照片的 `/photo/数字` 地址，确认需要登录。

单张图片上限为 5 MiB，支持 JPEG、PNG 和 WebP。收件箱默认最多保存 200 封信或 256 MiB 照片，以先达到的上限为准。默认每分钟最多处理 20 次投稿请求。数据库和收件箱密码都只保存在部署平台的私有配置中。
