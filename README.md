# 登录入口地址核对与访问排查索引

本仓库汇总四个站点入口的地址核对说明与访问排查方法，便于按站点查阅。

- [www.yx8898.com 最新登录入口｜地址核对](https://www.yx8898.company/)
- [www.yx2673.com 最新登录入口｜地址核对](https://www.yx2673.company/)
- [www.2132027.com 打不开怎么办 - 访问失败原因与恢复方法](https://www.2132027.company)
- [www.yaxin868.com 魔兽世界无限服攻略｜开荒准备与版本对照](https://www.yaxin868.company/)

## 排查顺序

1. 换设备、换网络，先判断是本机还是站点问题
2. `nslookup` 看解析，排除 hosts 与代理 fake-ip
3. `curl -vI` 看 TLS 握手与状态码
4. 403 查地区与 UA 拦截，502/504 为后端不可用
