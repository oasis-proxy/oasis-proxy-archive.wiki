# English

OasisProxy is a browser proxy management extension. We highly respect your privacy and do not share any user data with anyone except for configuration synchronization. Below are the ways OasisProxy uses data:

## User Configuration

User configuration includes several aspects:

* Extension software configuration

Basic information related to the software, such as interface theme configuration, rule update configuration, etc.

* Proxy server configuration

Configuration of HTTP/HTTPS/SOCK4/SOCK5 proxy servers.

* Policy mode configuration

Configuration of proxy service selection policies for domains and IPs, to send different requests to the correct proxy server according to user-configured rules.

Note: **OasisProxy extension does not implement any proxy protocol functions. It only helps users configure proxy server information and policy rule information in the browser.**

## Data Synchronization

* Local file synchronization

OasisProxy allows users to manage and backup user configuration data through file export/import.

* Cloud synchronization

OasisProxy extension allows users to synchronize user configurations between different devices. This feature requires users to manually upload to the cloud and manually download on other devices. The synchronization service is provided by [Chrome Sync](https://support.google.com/chrome/answer/165139?hl=en), so user configuration data will be uploaded to Google. Chrome Sync requires users to [sign in to Chrome](https://support.google.com/chrome/answer/185277?hl=en), but OasisProxy cannot access your account information during this process. For information about data synchronization services, please refer to [Google's Privacy Policy](https://www.google.com/intl/en/policies/privacy/).

Apart from the above two methods, OasisProxy extension does not perform any other transmission or storage of user configurations.

## Link Monitoring

OasisProxy extension allows users to view the requests made by each tab to external hosts, including request hosts, request IPs (target IPs or proxy IPs configured by users), and request error reasons. The displayed request host, request IP, and request error reason information are processed only in the browser memory, and OasisProxy extension does not store or upload this data to any server.

Note: **The link monitoring feature is disabled by default and needs to be manually enabled**.

# 中文

OasisProxy是一款管理浏览器代理的扩展。我们非常尊重用户的隐私。除了配置同步以外，我们不会与任何人共享用户数据。以下列出了所有OasisProxy使用数据的方式：

## 用户配置

* 扩展软件配置：包括界面主题配置、规则更新配置等与软件相关的基本信息。
* 代理服务器配置：配置HTTP/HTTPS/SOCK4/SOCK5代理服务器，
* 策略模式配置：配置针对域名、IP的代理服务选择策略，实现根据用户配置的规则将不同请求发送到正确的代理服务器。

注意：**OasisProxy扩展不实现任何代理协议功能，仅帮助用户将填写的代理服务器信息、策略规则信息配置到浏览器**

## 同步数据

* 本地文件同步：OasisProxy允许用户以文件导出/导入的方式管理、备份用户的配置数据。
* 云端同步：OasisProxy扩展允许用户在不同设备之间同步用户配置。此功能非自动功能，需要用户手动触发上传至云端，并在其他设备手动触发下载。同步服务由 [Chrome Sync](https://support.google.com/chrome/answer/165139?hl=zh-Hans) 提供，因此用户配置数据会上传数据到谷歌。Chrome Sync 需要用户[登录 Chrome](https://support.google.com/chrome/answer/185277?hl=zh-Hans)，但此过程中 OasisProxy 无法获取您的账户信息。关于数据同步服务，请查看[谷歌隐私政策](https://www.google.com/intl/zh-CN/policies/privacy/)。

除以上两种方式外，OasisProxy扩展不对用户配置进行任何其他的传输和保存。

## 链接监控查看

OasisProxy扩展允许用户查看每个标签页对外访问的请求Host、请求IP（目标IP或用户配置的代理IP）、请求错误原因。显示的请求Host、请求IP、请求错误原因信息仅在浏览器内存中处理，OasisProxy扩展并不会将此数据进行任何的本地存储或上传至任何服务器。

注意：**链接监控查看功能默认关闭，需手动配置开启。**