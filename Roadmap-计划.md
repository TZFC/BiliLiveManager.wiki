Roadmap 计划:
- [ ] 由主播弹幕指令提前触发checkin，并发弹幕反馈
- [ ] 由主播或管理员即时更改并刷新直播间设置
- [ ] repo展开空间里的合集
- [ ] 定期（或接近容量上限）清理数据库。（或许可以放到 AWS Lambda?）
- [ ] Host webpage on S3!
- [ ] Include ?? and haha frequency cluster timestamps in Ludeng Email 分析？？和哈哈在弹幕中集中出现的时刻，加入到下播邮件（使用b站新出的“大家都在说？” DM_INTERACTION）
- [ ] change keyword matching to regular expression
- [ ] PM subscribe to service 私信我以即时更改设置
- [ ] Change mysql access to async - Wait for aiomysql support sqlalchemy2.0

Maybe 有可能做的:
- [ ] Advanced spam danmaku identification 更高级的片哥识别
- [ ] AI Danmaku Sentiment Analysis and Summary 用AI对弹幕进行情緒分析与总结
- [ ] open API for Danmuji 对弹幕姬开放api
- [ ] open API for blivechat plug-in 制作blivechat插件
- [ ] open API for OSC 接入OSC