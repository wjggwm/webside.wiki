Q:Failed to decrypt

A:数据库连接密码加密配置有问题

Q:org.apache.shiro.session.UnknownSessionException: There is no session with id[xxx]

A:redis配置有问题，一般是redis数据库没有配置密码或密码错误，系统使用redis必须配置密码，密码默认为webside，如果启动后访问报错： 请检查redis是否配置正确并可正常连接

出现以上两种常见问题请仔细阅读部署说明
https://git.oschina.net/wjggwm/webside/wikis/deploy