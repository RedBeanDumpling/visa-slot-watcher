# 美国签证预约监控

Chrome 扩展 v0.14.6，用于查看预约日历并按日期范围提醒。自动检查和自动预约默认关闭。启用自动预约后，插件可以提交真实预约。请以网站的预约确认页为准。

下载 [插件与完整源码](visa-slot-watcher-0.14.6.zip)，解压。在 Chrome 扩展管理页启用开发者模式，选择「加载已解压的扩展程序」，选中含 manifest.json 的文件夹。新设备需自行配置。选择保存的登录信息会保存在本机 Chrome 扩展存储中，未经加密。

此修改版增加五分钟失败重试、限流后一小时冷却、定时检查恢复，以及提交前的日期和按钮核对。遇到人机验证时，请在网站上手动完成。源码包中包含 Node.js 测试。

基于 [yalewinters/visa-slot-watcher](https://github.com/yalewinters/visa-slot-watcher)，保留原作者署名及 CC BY-NC 4.0 许可，详见 LICENSE。
