# 开野远程 · 界面线稿

OpenFieldRemote interface wireframes: 105 screens in one file, with the steps between them. Texts are in Chinese.

**在线查看 / View online: <https://openfieldremote.com/wireframes/>**

| 编号 / Screens | 平台 / Platform |
| --- | --- |
| `M01`–`M44` | 电脑客户端 / apps for computers (drawn for macOS) |
| `A01`–`A34` | 手机客户端 / apps for phones (drawn for Android) |
| `W01`–`W12` | 网页版 / web version |
| `S01`–`S15` | 服务器管理后台 / server administration |

每个页面都有锚点，例如 `#a07`。Each screen has an anchor, for example `#a07`.

## 开发自己的客户端 / Build your own client

线稿可以用来设计和开发自己的客户端，配合[开源服务器](https://github.com/OpenFieldRemote/OpenFieldRemoteServer)和它的[协议文档](https://github.com/OpenFieldRemote/OpenFieldRemoteServer/blob/main/docs/spec/README.zh-CN.md)使用。[给 AI 编程助手的提示词](https://github.com/OpenFieldRemote/OpenFieldRemoteServer/blob/main/docs/client-prompt.zh-CN.md)写明了步骤。官方客户端不开源；“开野远程”、OpenFieldRemote 的名称和标志不能用于自己的产品。

You may use these wireframes to design and build your own client, together with the [open-source server](https://github.com/OpenFieldRemote/OpenFieldRemoteServer) and its [protocol](https://github.com/OpenFieldRemote/OpenFieldRemoteServer/blob/main/docs/spec/README.md). [A prompt for AI coding agents](https://github.com/OpenFieldRemote/OpenFieldRemoteServer/blob/main/docs/client-prompt.md) describes the steps. The official apps are closed source, and the OpenFieldRemote name and logo are not for your own product.

## 维护 / Maintenance

`index.html` is the only copy; edit it here. The website serves it: with `OpenFieldRemote/website` cloned beside this repository, run `make deploy` there.
