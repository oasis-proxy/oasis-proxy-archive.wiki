# English

# 中文

OasisProxy是一款管理浏览器代理的扩展。我们非常尊重用户的隐私。除了配置同步以外，我们不会与任何人共享用户数据。以下列出了所有OasisProxy使用数据的方式：

## 用户配置

* 扩展软件配置：包括界面主题配置、规则更新配置等与软件相关的基本信息。
* 代理服务器配置：配置HTTP/HTTPS/SOCK4/SOCK5代理服务器，
* 策略模式配置：配置针对域名、IP的代理服务选择策略，实现根据用户配置的规则将不同请求发送到正确的代理服务器。

注意：** OasisProxy扩展不实现任何代理协议功能，仅帮助用户将填写的代理服务器信息、策略规则信息配置到浏览器 **

## 同步数据

* 本地文件同步：OasisProxy允许用户以文件导出/导入的方式管理、备份用户的配置数据。
* 云端同步：OasisProxy扩展允许用户在不同设备之间同步用户配置。此功能非自动功能，需要用户手动触发上传至云端，并在其他设备手动触发下载。同步服务由 [Chrome Sync](https://support.google.com/chrome/answer/165139?hl=zh-Hans) 提供，因此用户配置数据会上传数据到谷歌。Chrome Sync 需要用户[登录 Chrome](https://support.google.com/chrome/answer/185277?hl=zh-Hans)，但此过程中 OasisProxy 无法获取您的账户信息。关于数据同步服务，请查看[谷歌隐私政策](https://www.google.com/intl/zh-CN/policies/privacy/)。

除以上两种方式外，OasisProxy扩展不对用户配置进行任何其他的传输和保存。

## 链接监控查看

OasisProxy扩展允许用户查看每个标签页对外访问的请求Host、请求IP（目标IP或用户配置的代理IP）、请求错误原因。显示的请求Host、请求IP、请求错误原因信息仅在浏览器内存中处理，OasisProxy扩展并不会将此数据进行任何的本地存储或上传至任何服务器。

注意：**链接监控查看功能默认关闭，需手动配置开启。**