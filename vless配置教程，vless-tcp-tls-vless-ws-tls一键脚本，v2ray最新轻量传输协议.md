v2ray最新轻量传输协议vless，与vmess不同，VLESS 不依赖于系统时间，认证方式同样为 UUID，但不需要 alterId，有说vless比vmess更快的，至于是不是自行体会吧。

vless支持基于首包长度的分流fallback，可以将长度<18或认证失败或无效协议转发到指定地址，注意fallback只适用于TCP模式下，其他模式不可以有这个配置项，值为空也不可以（会报错）。
vless目前没有加密，所以目前使用vless最安全的办法就是借用TLS加密通道，支持vless的v2ray core最低版本为4.27+，服务端需要更新版本，同时客户端也要去官网下载最新版本，官方release传送门。
vless+ws+tls1.3一键脚本
vless + ws + tls1.3一键脚本，搭建简单
此模式可以套CDN（执行一键脚本时不要开启CDN）
此模式使用nginx ws中转，相比vless+tcp+tls，多了一层ws，开销多一点
目前已测试centos7/ubuntu18.04/debian10均可以正常使用
未知问题请反馈https://t.me/atrandys
先放个一键脚本，修复了很久之前的v2ray+ws+tls1.3脚本，之前因为官方安装脚本更新无法使用，目前已正常使用。同时copy了一份稍微修改了一下配置文件，改为vless+ws+tls1.31的一键脚本，目前已测试centos7/ubuntu18.04/debian10均可以正常使用。

bash <(curl -L -s https://raw.githubusercontent.com/DuoBaoX/v2ray-ws-tls/master/vless_ws_tls.sh)
vless+tcp+tls一键脚本

vless + tcp + tls一键脚本，搭建也简单，已配置好fallbacks
此模式不可以套CDN
目前已测试centos7/ubuntu18.04/debian10均可以正常使用
未知问题请反馈https://t.me/atrandys
bash <(curl -L -s https://raw.githubusercontent.com/DuoBaoX/v2ray-ws-tls/master/vless_tcp_tls.sh)
vless+ws+tls配置文件

本文章转载：作者：atrandys，如若转载，请注明出处：https://www.atrandys.com/2020/77.html