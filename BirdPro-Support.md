# 观鸟影集技术支持 / Birding Album Support

观鸟影集是一款影集仅存本机的鸟类照片识别与私人影集 App。无需注册账号即可使用。

Birding Album is a bird identification and private bird-gallery app whose gallery is stored only on the device. No account registration is required.

> **当前服务状态 / Current service status:** 1.1.0（7）的 Release 配置已启用在线鸟类识别。首次识别会先要求明确同意；随后由用户主动选择的压缩鸟照与设备派生标识通过 HTTPS 直接发送给懂鸟 / HHOLOVE AI。 / Online bird identification is enabled in Release 1.1.0 (7). The first identification requires explicit consent; the compressed bird photo the user selects and a device-derived identifier are then sent directly to HHOLOVE AI over HTTPS.

公开支持页 / Public support page: https://github.com/SiMaJiaoTou/BirdingJournal/blob/main/BirdPro-Support.md

## 常见问题

### 无法选择照片

请在系统照片选择器中重新选择图片，并确认图片已完整下载到设备。观鸟影集只会读取你主动选择的照片。

### 识别失败或一直加载

在线识别需要网络连接，并依赖懂鸟 / HHOLOVE AI 的服务可用性。若识别失败或一直加载，请检查网络后重新选择照片再试；识别结果仅供自然观察参考。

首次在线识别前，观鸟影集会明确说明所选照片与设备派生标识将发送给第三方“懂鸟 / HHOLOVE AI”，并等待你点击同意。选择取消不会发送这些数据，你仍可使用本地功能。

懂鸟 / HHOLOVE 的服务协议说明，其可能将收到的信息用于改善服务与用户体验，并可能交由关联公司依照其隐私政策处理。你可以在“我的”→“会员与无限识别”→“隐私选择”中撤回同意、删除观鸟影集本机数据或发起服务商数据删除请求。

### 当前版本是否支持 iCloud 照片同步

1.1.0（7）的影集照片与缩略图仅保存在当前设备。本版本不包含 iCloud / CloudKit 影集功能，不申请或使用 iCloud / CloudKit 权限，也不会向其上传影集内容。该版本也不提供英文百科联网翻译，不会向火山引擎 Ark 发送百科文本。

如果你曾使用提供 iCloud 影集同步的旧版本，旧版本可能已在你的 Apple Account 私有 CloudKit 数据库中留下副本。升级、在 App 内清除本机数据或卸载 App 都不会自动删除或证明已经删除这些云端副本；1.1.0（7）也没有查看或删除它们的 App 内入口。

如需处理旧副本，请在 iPhone 或 iPad 打开“设置”→“[你的姓名]”→“iCloud”→“储存空间”或“管理账户储存空间”。如果列表中出现“观鸟影集 / Birding Album”，点入后按系统提供的“从 iCloud 删除数据”等选项操作。系统版本不同，名称会变化，且应用或删除选项未必会显示；操作前请先保留所需副本。详见 [Apple 的 iCloud 储存空间说明](https://support.apple.com/108922)。若未看到应用或删除选项，请邮件联系支持；我们可以协助核查，但当前 App 不能代为删除或确认删除。

### 如何恢复购买

打开 App，进入“我的”→“会员与无限识别”，点击“恢复购买”。请使用完成原购买的 Apple ID，并保持联网。

### 会员价格

- 观鸟影集年度会员：人民币 ¥59/年，自动续订。
- 观鸟影集终身会员：人民币 ¥129，一次购买。

实际价格和币种以 App Store 购买页显示为准。年度订阅可在 Apple ID 的订阅设置中管理或取消。

### 如何删除本地数据

影集、识别次数和设置会保存在 App 本地沙盒中。进入“我的”→“会员与无限识别”→“隐私选择”，可以在两步确认后清除本机照片与缩略图、旧识别额度记录与未完成额度操作、本地设置和在线识别同意；旧额度记录删除后，App 按新安装状态显示初始可用次数。此操作只清除当前设备，不删除旧 CloudKit 副本或 Apple 管理的购买记录。

第三方已经收到的识别请求数据适用其自身保存规则。“隐私选择”中的邮件入口只会发起请求并由我们协调懂鸟 / HHOLOVE；在服务商明确确认前，不代表第三方数据已经删除。

## 联系支持

一般技术问题请在 [观鸟影集支持中心](https://github.com/SiMaJiaoTou/BirdingJournal/issues) 提交，并注明设备型号、系统版本、App 版本和复现步骤。隐私、访问或删除请求请直接发送至 [twotheegg@gmail.com](mailto:twotheegg@gmail.com)。不要在公开 issue 中上传照片、设备标识或其他敏感信息。

## Policies

- [隐私政策 / Privacy Policy](https://github.com/SiMaJiaoTou/BirdingJournal/blob/main/BirdPro-Privacy.md)
- [Apple 标准许可协议 / Standard EULA](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/)

---

## English FAQ

- **Photo picker:** Re-select the image and make sure it has finished downloading to the device.
- **Identification issues:** Online identification requires a network connection and depends on HHOLOVE AI (懂鸟) availability. Before the first request, the app asks for explicit consent to send the compressed selected photo and a device-derived identifier directly to HHOLOVE over HTTPS. HHOLOVE's agreement says it may use received information to improve its services and user experience and may provide it to affiliates under its privacy policy. Cancelling sends neither item and leaves local features available. If a request fails, check the connection, select the photo again, and retry. Results are for nature-observation reference only.
- **iCloud and English translation in this release:** Release 1.1.0 (7) stores gallery photos and thumbnails only on the current device. It includes no iCloud / CloudKit gallery feature and requests or uses no iCloud / CloudKit entitlement. Online English encyclopedia translation is also disabled, so this release does not send encyclopedia text to Volcano Engine Ark. If an earlier version offered sync, it may have left copies in the Apple Account's private CloudKit database. Updating, clearing local data, or uninstalling does not automatically delete—or prove deletion of—those copies, and 1.1.0 (7) has no in-app interface to view or delete them.
- **Earlier-version iCloud copies:** On iPhone or iPad, open **Settings → [your name] → iCloud → Storage or Manage Account Storage**. If Birding Album appears, open it and follow any system option such as Delete Data from iCloud. Labels vary by OS version, and the app or deletion option might not appear; preserve any copy you need first. Apple manages this path. See [Apple's iCloud storage guidance](https://support.apple.com/108922). If no app or deletion control appears, email support; we can help investigate, but the current app cannot delete or confirm deletion for you.
- **Privacy choices:** Open **Me → Membership & Unlimited Identification → Privacy Choices** to withdraw consent, delete on-device Birding Album data, or start a provider-data deletion request.
- **On-device clearing:** The two-step clearing flow clears local photos and thumbnails, the old credit ledger and unfinished credit operations, local settings, and identification consent. It affects only the current device and does not delete old CloudKit copies or Apple-managed purchase records. After the old ledger is removed, the app displays the fresh-install initial allowance.
- **Provider deletion:** The email entry starts a request that we coordinate with HHOLOVE. Third-party deletion is not complete until the provider explicitly confirms it.
- **Restore purchases:** Open **Me → Membership & Unlimited Identification → Restore Purchases** while signed in with the Apple ID used for the purchase.
- **China pricing:** Annual membership is ¥59/year and auto-renews; lifetime membership is a one-time ¥129 purchase. The App Store purchase sheet shows the authoritative local price and currency.
- **Support:** Open an issue in the [Birding Album Support Center](https://github.com/SiMaJiaoTou/BirdingJournal/issues) for general technical help. Email [twotheegg@gmail.com](mailto:twotheegg@gmail.com) for privacy, access, or deletion requests. Do not post photos or other sensitive information publicly.
