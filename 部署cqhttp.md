# 下载go-cqhttp

从go-cqhttp的[Releases](https://github.com/Mrs4s/go-cqhttp/releases)下载最新版本的可执行文件。

解压得到可执行文件`go-cqhttp`

# 安装

在`/opt/bot`下新建文件夹`cqhttp`，并将可执行文件`go-cqhttp`放置到文件夹内并赋予可执行权限

```bash
mkdir -p /opt/bot/cqhttp
mv go-cqhttp /opt/bot/cqhttp/
chmod +x /opt/bot/cqhttp/go-cqhttp
```

# 配置和运行

进入`/opt/bot/cqhttp/`文件夹下，执行`go-cqhttp`

```bash
cd /opt/bot/cqhttp
./go-cqhttp
```

按下<key>Ctrl</key>+<key>C</key>退出，此时文件夹内会自动生成默认的`config.json`文件

编辑`config.json`和下面一致

```json
{
    "uin": <QQ号码>,
    "password": "<QQ密码>",
    "encrypt_password": false,
    "password_encrypted": "",
    "enable_db": true,
    "access_token": "<一段随机字符串作为AccessToken>",
    "relogin": true,
    "relogin_delay": 3,
    "ignore_invalid_cqcode": false,
    "force_fragmented": true,
    "heartbeat_interval": 180,
    "http_config": {
        "enabled": false,
        "host": "0.0.0.0",
        "port": 5700,
        "timeout": 0,
        "post_urls": {}
    },
    "ws_config": {
        "enabled": true,
        "host": "127.0.0.1",
        "port": 6700
    },
    "ws_reverse_servers": [
        {
            "enabled": false,
            "reverse_url": "ws://you_websocket_universal.server",
            "reverse_api_url": "ws://you_websocket_api.server",
            "reverse_event_url": "ws://you_websocket_event.server",
            "reverse_reconnect_interval": 3000
        }
    ],
    "post_message_format": "string",
    "debug": false,
    "log_level": ""
}
```

需要必须修改的地方为：

- `uin`: QQ号码
- `password`: QQ密码
- `access_token`: 一段随机字符串作为AccessToken，后面部署机器人还要使用

建议修改的地方为：

- `heartbeat_interval`：心跳包间隔，视情况而定，这里使用180秒（三分钟）
- `http_config.enabled`: 关闭http，默认使用ws
- `ws_config.host`: 改为`127.0.0.1`更加安全

再次执行`./go-cqhttp`，未开启设备锁即可成功登陆，如果账号开启了设备锁请按照提示操作后也可成功登陆。

# 使用 systemd

```ini
[Unit]
Description=cqhttp service
After=network.target rc-local.service
Requires=rc-local.service

[Service]
Type=simple
WorkingDirectory=/opt/bot/cqhttp
User=root
Group=root
ExecStart=/opt/bot/cqhttp/go-cqhttp
RemainAfterExit=yes
```

