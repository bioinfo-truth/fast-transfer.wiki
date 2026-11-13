# 夸克网盘与 OpenList 接入候选

2026-11-13。用户提出为 OpenList 增加夸克网盘作候选交付后端；当前并无夸克账号接入、小文件上传、分享、领取或实际性能验收。已有百度订单仍由另一会话运行，不改变其服务和配置。

[OpenList 文档](https://doc.oplist.org/guide/drivers/quark)列出夸克 Cookie、TV 扫码与 Open 驱动，说明相关接口基于历史逆向实现且项目不主动维护；其中 Open 名称不代表正式开放接口，页面所述流程需要 AppID、SignKey 及在线刷新服务，不应假设现有百度 OAuth 可以复用。TV 驱动文档说明可使用手机客户端扫码，实际账号资格及上传能力待测；凭据不应发送到聊天或发布。

[OpenList v4.2.9 Quark Open 上传实现](https://github.com/OpenListTeam/OpenList/blob/v4.2.9/drivers/quark_open/driver.go)在输入不携带所需 MD5、SHA-1 时调用完整缓存流程。实际磁盘占用仍取决于驱动和输入类型，不能以此推断所有驱动都相同或所有输入均零落盘。小文件试验应实测临时目录及系统空闲空间；进行中的百度任务占用需纳入共享资源预算。

夸克还提供[官方公开 Skill/CLI](https://github.com/quark-clouddrive/quarkclouddrive_offical)，文档介绍 OAuth、上传及分享。其授权和凭据格式不应假定与 OpenList 通用；可作为独立候选比较。商业许可、帐号权限、传输速度、文件大小及分享领取限制均待核实。

下一步在不干扰既有订单前提下，确定用户已有账号与授权方式，优先独立隔离测试环境，以公开小文件验证登录、上传、回读摘要、分享及境内领取，记录磁盘和内存；结果通过后再逐级扩大文件。当前不采购会员、不公开帐号、凭据、分享链接或客户信息；执行工作沿用相关现有 Issue 跟踪。
