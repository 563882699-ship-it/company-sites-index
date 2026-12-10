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

## 文件名索引页

按关键词整理的入口核对笔记，每条对应一个目标站：

- [2026专栏月度经验:www.yx8898.company_地址核对](https://github.com/563882699-ship-it/kb-2026-1210/blob/main/2026%E4%B8%93%E6%A0%8F%E6%9C%88%E5%BA%A6%E7%BB%8F%E9%AA%8C:www.yx8898.company_%E5%9C%B0%E5%9D%80%E6%A0%B8%E5%AF%B9.md)
- [2026今日推荐榜:www.yx2673.company_打不开怎么办](https://github.com/563882699-ship-it/kb-2026-1210/blob/main/2026%E4%BB%8A%E6%97%A5%E6%8E%A8%E8%8D%90%E6%A6%9C:www.yx2673.company_%E6%89%93%E4%B8%8D%E5%BC%80%E6%80%8E%E4%B9%88%E5%8A%9E.md)
- [2026官方教程:www.yx8898.company_验证码不显示](https://github.com/563882699-ship-it/kb-2026-1210/blob/main/2026%E5%AE%98%E6%96%B9%E6%95%99%E7%A8%8B:www.yx8898.company_%E9%AA%8C%E8%AF%81%E7%A0%81%E4%B8%8D%E6%98%BE%E7%A4%BA.md)
- [2026理论体系:www.2132027.company_访问排查](https://github.com/563882699-ship-it/kb-2026-1210/blob/main/2026%E7%90%86%E8%AE%BA%E4%BD%93%E7%B3%BB:www.2132027.company_%E8%AE%BF%E9%97%AE%E6%8E%92%E6%9F%A5.md)
- [2026第一必入:www.yaxin868.company_魔兽世界攻略](https://github.com/563882699-ship-it/kb-2026-1210/blob/main/2026%E7%AC%AC%E4%B8%80%E5%BF%85%E5%85%A5:www.yaxin868.company_%E9%AD%94%E5%85%BD%E4%B8%96%E7%95%8C%E6%94%BB%E7%95%A5.md)
- [2026第一蓝皮书:www.yx2673.company_登录入口核对](https://github.com/563882699-ship-it/kb-2026-1210/blob/main/2026%E7%AC%AC%E4%B8%80%E8%93%9D%E7%9A%AE%E4%B9%A6:www.yx2673.company_%E7%99%BB%E5%BD%95%E5%85%A5%E5%8F%A3%E6%A0%B8%E5%AF%B9.md)
- [README](https://github.com/563882699-ship-it/kb-2026-1210/blob/main/README.md)
