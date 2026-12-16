# 宽基行情监测

用 Windows 电脑或安卓手机跟踪 **22 只 A 股宽基指数**和 **22 只宽基 ETF**。盘中看突破、放量和重要快讯，收盘后用多周期 K 线复盘。两端独立运行，无需登录、交易账户或付费 MCP。

| 设备 | 下载安装 | 使用指南 |
| --- | --- | --- |
| Windows 10 / 11 x64 | [**Windows v1.3.1 · EXE**](https://github.com/icccccccccy/kuanji-watch/releases/download/v1.3.1/KuanjiWatch-v1.3.1-Windows-x64-Setup.exe)　16.37 MiB | [安装、升级与桌面提醒](docs/Windows安装说明.txt) |
| Android 8.0 及以上 | [**Android v1.3.0 · APK**](https://github.com/icccccccccy/kuanji-watch/releases/download/v1.3.1/KuanjiWatch-v1.3.0-Android.apk)　161 KiB | [安装与后台监测](docs/安卓安装说明.txt) |

[版本记录](https://github.com/icccccccccy/kuanji-watch/releases)　·　[下载 SHA-256 校验文件](https://github.com/icccccccccy/kuanji-watch/releases/download/v1.3.1/SHA256SUMS.txt)　·　[在线核对校验值](docs/SHA256SUMS.txt)

本次更新在 Windows 端加入内置收盘报告，安卓端沿用 v1.3.0。请从上表或 Releases 的 **Assets** 下载安装包。GitHub 自动生成的 Source code 压缩包仅含本仓库的介绍和说明文件。

## 在同一个窗口看收盘报告

打开 Windows 版，选中要复盘的指数，点 **收盘报告**。报告会直接显示在当前窗口。切换 **日 K、周 K、月 K** 比较不同周期的走势，再打开 **ETF 收盘复核** 查看当日异动。点左上角 **返回行情** 或按 **Esc** 继续看盘。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/reviewDark.png">
  <img src="images/review.png" alt="Windows 内置收盘报告，提供返回行情、多周期 K 线和 ETF 收盘复核入口" width="100%">
</picture>

## 把快讯放到走势图上看

在 **财经快讯** 里选择一条消息，或点分时图上的金色标记，查看发布时间和前后 5、15 分钟的涨跌。以消息发布所在分钟的实际点位为基准，缺数据、跨午休或跨交易日时不做推算。时间上的接近无法证明因果关系。

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/WindowsNewsDark.png">
  <img src="images/WindowsNewsChart.png" alt="Windows 版财经快讯和行情图上的新闻标记" width="100%">
</picture>

| 公开来源 | 正常检查间隔 |
| --- | --- |
| 财联社移动电报、金十公开快讯 | 约 15 秒 |
| Bloomberg Markets RSS、Google 新闻聚合的 Reuters 标题 | 约 60 秒 |

重要性依据来源标记和关键词判断，可能误报或漏报。启动时静默加载历史消息，之后新收到且发布不超过 5 分钟的重要消息可触发提醒。实际到达时间受来源更新、转载、地区网络和限流影响，部分原文需要订阅。

## 手机上查看快讯、异动和图表

<p align="center">
  <img src="images/AndroidNews.png" width="31%" alt="安卓快讯列表">
  <img src="images/AndroidNewsMoves.png" width="31%" alt="安卓消息与市场变化对照">
  <img src="images/AndroidNewsChart.png" width="31%" alt="安卓指数图表与新闻标记">
</p>

- **指数行情**　查看科创 50、沪深 300、中证 A500 等指数的支撑压力、突破回踩、跌破反抽和 MA20、MA60 穿越。安卓端点开指数可切换分时及日、周、月 K 线，查看简化缠论分笔。
- **ETF 异动**　将 1 分钟和 5 分钟的成交量与历史同一时刻的中位数比较。点开记录可检查相近规模反复成交、固定间隔成交、单只异常放量和多只同步放量的触发依据。
- **界面设置**　可切换深浅主题，分别开关液态玻璃和减少动态效果。具体显示效果取决于设备和 WebView 版本。

## 保持盘中提醒运行

**Windows**　需要 .NET Framework 4.8，完整图表界面需要 WebView2。升级前从系统托盘退出程序，卸载旧版后安装新版，保留本机行情记录。平时关闭主窗口会隐藏到托盘，电脑睡眠或退出程序会中断监测。

**安卓**　需要系统 WebView。每个交易日北京时间 09:20 起、15:00 前，到“设置”允许系统通知并开启后台监测，当日 15:10 自动停止，下一交易日需重新开启。手机省电策略可能影响通知。

交易时段约每 10 秒请求一次行情，首次加载历史基准需要时间。以各品种显示的报价时间为准。记录保存在各自设备上，不跨设备同步。

## 安装与数据说明

Windows 安装包未使用商业代码签名证书，安卓安装包由项目自行签名。安卓端已做联网和模拟界面测试，尚未完成真机安装及锁屏通知验证。请按设备安全策略安装并核对校验值。

行情来自新浪财经、腾讯行情、雪球、中证指数等公开服务，使用范围以各来源规定为准。公开成交片段可能合并多笔交易，无法据此认定下单账户或特定机构参与。成交额不等于净流入。应用仅供行情观察，不提供交易功能或投资建议。
