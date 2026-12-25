# clash-shadowrocket-ai-rules

实机使用环境：
MacBook Pro + MacOS 27.0 + Clash Verge V2.5.5
iPhone + iOS 27.0 + Shadowrocket

解决问题与实际使用效果：
Mac：日常使用Whatsapp或者Antigravity时需要开启TUN服务，但是开启TUN服务后部分国内服务如微信会遇到图片加载慢的问题
iPhone：使用Siri AI必须要开启Proxy模式，同样国内服务如微信会遇到加载慢的问题

Mac：使用这个配置文件后开启TUN服务并勾选RULE模式，能正常使用Whatsapp、Antigravity、Siri AI，且国内软件和iMessage同步、邮箱同步、日历同步等不受影响
iPhone：使用配置开启Config模式后，国内外软件正常使用无感，Siri AI常驻可用，视觉识别和ChatGPT扩展均正常使用

需要注意事项：
1.如果想要用Siri AI，首先你的帐号资质需要能够正常获取，这个配置只是为了正确连接海外网络
2.如果想要用Siri AI，使用的节点必须要支持UDP，Shadowrocket设置里也需要打开UDP支持（因为苹果的私有云计算需要UDP，不然会出现访问驳回
3.Clash Verge要打开IPV6支持

使用教程：
iOS：请直接使用轻量实测版 `SR Customized Config.conf`（原 `Shadowrocket CC.conf` 已停用且不再维护，仅作历史归档）。下载 conf 到 File.app 后，直接 Preview 打开，底部会有 Shadowrocket 的跳转按钮，点击后自动导入，然后点击配置文件，点 Use Config 即可使用，然后回到主界面选择机场与节点，最后返回首页，Global Routing 选择 Config 打开 VPN 即可。建议同时开启 Shadowrocket「按需连接（Connect On Demand）」，确保重启解锁后自动拉起 VPN。
Mac：下载 `Merge.yaml`，打开 Clash Verge，在 Profiles 里面找到 Global Extend Config，右键点击 Edit file，将 yaml 里面的内容完全复制粘贴进去保存即可（覆盖不是追加），也可以前往 `/Users/[username]/Library/Application Support/io.github.clash-verge-rev.clash-verge-rev/profiles/` 替换 `Merge.yaml`。然后打开 TUN 即可。

最新更新（V3.3 / 2026-12-25）：
- **新增中国大陆政务网站强制直连**（`SR Customized Config.conf` & `Merge.yaml`）：新增 `gov.cn` 全量直连（覆盖国务院、国家及各省市税务局/电子税务局、市场监管/工商、企业信用公示、公安交管 122、医保人社、各省市政务服务网等），并补充财税发票平台、央行征信、12306、学信网、国际贸易单一窗口与政务 CA 数字证书机构直连；同步加入 `skip-proxy` / `always-real-ip` / `dns.fake-ip-filter` 避免 Fake-IP 导致政务网或 CA 证书登录异常。

历史更新（V3.2 / 2026-12-22）：
- **国内外推送全保障**（`SR Customized Config.conf` & `Merge.yaml`）：补全 APNs 端点（`courier.push.apple.com` / `init.push.apple.com` / `DST-PORT,2197`），并前置 Telegram（含全量 IPv4/IPv6 CIDR `no-resolve`）、WhatsApp（含 `DST-PORT,5222`）与 X/Twitter 核心域名，确保海外 App 通知服务扩展（NSE）秒开不超时、国内外推送均可稳定送达。
- **国内高频软件分流加固**：在两份配置中内联加固微信、QQ/腾讯系、抖音/字节系、淘宝/支付宝、小红书、微博、知乎、B站、京东、美团、拼多多、网易等高频直连规则；同步在 `SR Customized Config.conf` 新增 `always-real-ip` 与扩充 `skip-proxy`，在 `Merge.yaml` 扩充 `dns.fake-ip-filter` 并关闭 `store-fake-ip`，消除国内 App 图片加载慢与缓存污染问题；同时移除 `SR Customized Config.conf` 中可能误伤抖音静态资源的 `sf3-ttcdn-tos.pstatp.com` 拦截项。
- **修复 Find My / 天气等系统小组件在 VPN 下异常**：在两份配置中精准放行 Find My（`fmipmobile` / `fmfmobile` / `findmy.apple.com`）、CoreLocation 定位（`gs-loc*.apple.com` / `cl1~5.apple.com`）、地图直连子域、高德与天气小组件的真实 IP 解析与直连规则，同时严格避开 `gspe1-ssl.ls.apple.com`、`gateway.icloud.com`、`mask*.icloud.com` 等 Siri / Apple Intelligence 端点，确保小组件秒刷且不影响 Siri AI。
- **标记归档**：标注 `Shadowrocket CC.conf` 已停用，不再维护。

历史更新（V3.0 / 2026-11-27）：
- 修复 Apple Maps 加载极慢及 Find My 地图无法加载的问题（`Merge.yaml` & `SR Customized Config.conf`）：移除宽泛的 `ls.apple.com`、`gspe35-ssl.ls.apple.com` 与 `apple-dns.net` 代理规则，仅精准保留 `gspe1-ssl.ls.apple.com` 和 `mask*.apple-dns.net` 走代理以保 Apple Intelligence，同时显式直连苹果地图与高德相关域名。
- `SR Customized Config.conf` 将 APNs（`push.apple.com` / `push-apple.com.akadns.net` / `DST-PORT,5223`）调整为走代理，以解决 Telegram / X 无法收到系统推送横幅的问题。

具体的文档参考仓库内的 `README BY AI.md`。
