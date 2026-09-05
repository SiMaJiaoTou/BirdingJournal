# 观鸟影集隐私政策 / Birding Album Privacy Policy

生效日期 / Effective date: 2026-09-05

观鸟影集是一款影集仅存本机的鸟类照片整理与识别应用。本政策说明应用在提供照片影集、AI 鸟类识别、识别次数与会员购买功能时如何处理信息。

Birding Album is a bird photo organizer and identification app whose gallery is stored only on the device. This policy explains how information is handled when the app provides its gallery, AI bird identification, recognition-credit, and membership features.

> **当前服务状态 / Current service status:** 1.1.0（7）的 Release 配置已启用在线鸟类识别。只有你主动选择照片、明确同意传输并发起识别后，App 才会把压缩后的照片和设备派生标识通过 HTTPS 直接发送给懂鸟 / HHOLOVE AI；取消同意不会发送该次数据。该版本的影集照片与缩略图仅保存在当前设备，不包含 iCloud / CloudKit 影集功能，也不申请或使用 iCloud / CloudKit 权限；英文百科联网翻译也处于关闭状态，不会向火山引擎 Ark 发送百科文本。如果你曾使用提供 iCloud 影集同步的旧版本，升级不会自动删除旧版本可能已在你的 Apple Account 私有 CloudKit 数据库中留下的副本。 / Release 1.1.0 (7) enables online bird identification. Only after you deliberately select a photo, explicitly consent, and start identification does the app send the compressed photo and a device-derived identifier directly to HHOLOVE AI over HTTPS. Cancelling consent sends neither item for that request. Gallery photos and thumbnails in this release are stored only on the current device. It includes no iCloud / CloudKit gallery feature and requests or uses no iCloud / CloudKit entitlement. Online English encyclopedia translation is disabled, so it does not send encyclopedia text to Volcano Engine Ark. If you previously used a version that offered iCloud gallery sync, upgrading does not automatically delete copies that version may have left in your Apple Account's private CloudKit database.

公开页面 / Public page: https://github.com/SiMaJiaoTou/BirdingJournal/blob/main/BirdPro-Privacy.md

## 1. 我们处理的信息 / Information We Process

- **照片**：只有在你主动选择照片时，观鸟影集才会读取相应内容。加入影集的照片及缩略图仅保存在当前设备的应用本地沙盒中。
- **AI 识别请求**：首次在线识别前，观鸟影集会先征求你的明确同意。只有你点击“同意并继续”并主动发起识别后，应用才会压缩所选照片，并通过 HTTPS 将其直接发送至第三方“懂鸟 / HHOLOVE AI”鸟类识别服务（`ai.open.hhodata.com`，由两氢一氧（浙江）数字科技有限公司运营）。同一请求还包含由 Apple `identifierForVendor` 派生的设备标识，因此服务商可以把照片与该设备标识关联；该标识不是你的姓名、电话或 Apple ID。
- **购买信息**：年度会员与终身会员由 Apple StoreKit 处理。观鸟影集读取 Apple 返回并验证的商品和权益状态；应用不会取得你的完整支付卡信息。
- **识别次数与本地设置**：剩余次数、月度领取记录和未完成的本地操作状态保存在设备上的应用存储中。
- **联网校时**：领取月度次数时，应用向 `www.apple.com` 发送不含照片或笔记的 HTTPS HEAD 请求，并读取服务器的 `Date` 响应头，以降低修改设备时间重复领取的风险。该网络请求可能向 Apple 暴露常规网络信息，例如 IP 地址和 User-Agent。

- **Photos**: Birding Album accesses only photos you actively select. Photos added to the gallery and their thumbnails are stored only in the app's local sandbox on the current device.
- **AI identification requests**: Birding Album asks for your explicit consent before the first online-identification request. Only after you tap “Agree & Continue” and deliberately start identification does the app compress the selected photo and send it directly over HTTPS to the third-party HHOLOVE AI (懂鸟) bird-identification service at `ai.open.hhodata.com`, operated by 两氢一氧（浙江）数字科技有限公司. The same request includes an identifier derived from Apple's `identifierForVendor`, so the provider can associate the photo with that device-derived identifier; it is not your name, phone number, or Apple ID.
- **Purchase information**: Annual and lifetime membership purchases are processed by Apple StoreKit. Birding Album reads Apple's verified product and entitlement status; the app does not receive your full payment-card details.
- **Recognition credits and local settings**: Your remaining credits, monthly reward record, and unfinished local-operation state are stored on the device in app storage.
- **Network time verification**: When you claim the monthly reward, the app sends an HTTPS HEAD request containing no photos or notes to `www.apple.com` and reads the server's `Date` header to reduce device-clock abuse. This request may expose ordinary network metadata, such as IP address and User-Agent, to Apple.

## 2. 使用目的 / How Information Is Used

观鸟影集将上述信息用于提供本机照片影集、返回鸟类识别结果、维护识别次数、防止月度奖励重复领取、验证会员权益、恢复购买和排查服务故障。观鸟影集不会将照片或设备标识用于定向广告。懂鸟 / HHOLOVE 会依照其条款和隐私政策处理其收到的信息。

Birding Album uses the information above to provide the on-device photo gallery, return bird-identification results, maintain recognition credits, prevent duplicate monthly rewards, verify membership, restore purchases, and troubleshoot service failures. Birding Album does not use photos or device identifiers for targeted advertising. HHOLOVE processes the information it receives under its own terms and privacy policy.

## 3. 第三方服务 / Third-Party Services

在线识别由[懂鸟 / HHOLOVE AI](https://ai.open.hhodata.com/)直接提供，可查阅其[服务协议](https://ai.open.hhodata.com/AI-agreement.pdf)。该协议说明，服务商可能将收到的信息用于改善服务与用户体验、交由关联公司依照其隐私政策处理，并在法律、安全、学术研究或公共利益等协议列明的情形下披露。AI 识别提供商、Apple StoreKit 与 Apple 网站会依照各自政策处理其收到的信息。照片提交后可能受识别提供商的日志、缓存、安全和合规措施约束；观鸟影集无法控制第三方的全部内部处理，也不承诺服务商固定的保存期限或自动删除结果。请仅提交你有权处理的照片，且不要在照片中包含不必要的敏感信息。

观鸟影集展示由懂鸟 / HHOLOVE 提供的百科文本时，来源标注为“来源：懂鸟 / HHOLOVE”；该文本依照 [Creative Commons Attribution 4.0 International（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/)使用。

Online identification is provided directly by [HHOLOVE AI (懂鸟)](https://ai.open.hhodata.com/); its [service agreement](https://ai.open.hhodata.com/AI-agreement.pdf) is available online. The agreement states that the provider may use received information to improve its services and user experience, provide it to affiliates for handling under its privacy policy, and disclose it in circumstances described in the agreement, including legal, security, academic-research, or public-interest grounds. The AI provider, Apple StoreKit, and Apple's website process information they receive under their own policies. Submitted photos may be subject to the identification provider's logging, caching, security, and compliance practices; Birding Album cannot control every aspect of a third party's internal processing and does not promise a fixed provider retention period or automatic provider deletion. Submit only photos you are entitled to process and avoid unnecessary sensitive information in them.

When Birding Album displays encyclopedia text supplied by HHOLOVE (懂鸟), it is attributed as “Source: HHOLOVE / 懂鸟” and used under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## 4. 你的选择与同意 / Your Choice and Consent

在你明确同意前，观鸟影集不会把所选照片或设备派生标识发送给在线识别服务。你可以取消提示；取消后不会进行该次传输，仍可使用不需要在线识别的本地功能。同意版本会保存在本设备的 App 存储中，以便后续由你主动发起的识别继续进行。你可以在“我的”→“会员与无限识别”→“隐私选择”中撤回同意；撤回后，下次在线识别前会再次征求同意。

Before you explicitly consent, Birding Album does not send the selected photo or device-derived identifier to the online identification service. You can cancel the notice; that request will not be transmitted, and local features that do not require online identification remain available. The accepted consent version is stored in the app's local storage so later identifications you initiate can proceed. You can withdraw consent under **Me → Membership & Unlimited Identification → Privacy Choices**; Birding Album will ask again before the next online identification.

## 5. 保存与删除 / Retention and Deletion

影集照片与缩略图、识别次数和设置仅保存在当前设备。1.1.0（7）不包含 iCloud / CloudKit 影集功能，不申请或使用 iCloud / CloudKit 权限，也不会向其上传影集内容。如果你曾使用提供同步功能的旧版本，旧版本可能已在你的 Apple Account 私有 CloudKit 数据库中留下副本；升级到 1.1.0（7）、在 App 内清除本机数据或卸载 App 都不会自动删除或证明已经删除这些云端副本。本版本没有查看、枚举或删除这些旧 CloudKit 副本的 App 内入口。

你可以在“隐私选择”中通过两步确认清除本机数据，包括本机影集照片与缩略图、旧识别额度记录与未完成额度操作、本地设置和在线识别同意；旧额度记录删除后，App 按新安装状态显示初始可用次数。此操作只影响当前设备，不删除旧 CloudKit 副本，也不删除 Apple 管理的 App Store 购买记录。

如需处理旧版本可能留下的 iCloud App 数据，请先在 iPhone 或 iPad 打开**“设置”→“[你的姓名]”→“iCloud”→“储存空间”或“管理账户储存空间”**。如果列表中出现“观鸟影集 / Birding Album”，点入后再按系统提供的“从 iCloud 删除数据”等选项操作。Apple 的界面名称会因系统版本而异，而且该应用或删除选项未必会显示；操作前请先保留所需副本。此路径由 Apple 管理，当前 1.1.0（7）无法确认、撤销或代为执行。参见 [Apple 的 iCloud 储存空间说明](https://support.apple.com/108922)。若未看到应用或删除选项，请发送邮件至 [twotheegg@gmail.com](mailto:twotheegg@gmail.com)；我们可以协助核查，但不能声称已从 App 内删除云端副本。

第三方已经收到的请求数据适用其自身规则，且懂鸟 / HHOLOVE 的公开协议未给出观鸟影集可执行的自动删除接口或固定保存期限；“隐私选择”提供邮件请求入口，由我们联系服务商处理，但在服务商明确确认前不代表第三方删除已经完成。

Gallery photos and thumbnails, recognition credits, and settings are stored only on the current device. Release 1.1.0 (7) includes no iCloud / CloudKit gallery feature, requests or uses no iCloud / CloudKit entitlement, and does not upload gallery content there. If you previously used a version that offered sync, that version may have left copies in your Apple Account's private CloudKit database. Upgrading to 1.1.0 (7), clearing on-device data, or uninstalling the app does not automatically delete—or prove deletion of—those cloud copies. This release has no in-app interface to view, enumerate, or delete them.

Privacy Choices provides a two-step on-device clearing flow for local gallery photos and thumbnails, the old recognition-credit ledger and unfinished credit operations, local settings, and online-identification consent. After the old ledger is removed, the app displays the fresh-install initial allowance. This affects only the current device; it does not delete old CloudKit copies or Apple-managed App Store purchase records.

To address iCloud app data that an earlier version may have left, first open **Settings → [your name] → iCloud → Storage or Manage Account Storage** on iPhone or iPad. If Birding Album appears, open it and follow any system option such as Delete Data from iCloud. Labels vary by OS version, and the app or a deletion option might not be shown; preserve any copy you need before deleting. Apple manages this path, and Release 1.1.0 (7) cannot verify, undo, or perform the action for you. See [Apple's iCloud storage guidance](https://support.apple.com/108922). If the app or deletion control does not appear, email [twotheegg@gmail.com](mailto:twotheegg@gmail.com). We can help investigate but cannot claim that the current app deleted a cloud copy.

Request data already received by a third party is subject to that provider's practices, and HHOLOVE's public agreement does not provide Birding Album with an automatic deletion interface or a fixed retention period. Privacy Choices provides an email request link so we can coordinate with the provider, but third-party deletion is not complete until the provider explicitly confirms it.

## 6. 安全与政策更新 / Security and Policy Changes

观鸟影集使用 HTTPS 传输联网请求，并依赖 Apple 的签名交易验证会员权益。任何系统都无法保证绝对安全。功能或数据处理方式发生实质变化时，我们会更新本政策与生效日期。

App 的使用同时受 [Apple 标准最终用户许可协议（EULA）](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/)约束。

Birding Album uses HTTPS for network requests and relies on Apple's signed transaction verification for membership entitlements. No system can guarantee absolute security. We will update this policy and its effective date when features or data handling materially change.

Use of the app is also governed by the [Apple Standard End User License Agreement (EULA)](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/).

## 7. 联系我们 / Contact Us

隐私问题、访问或删除请求请发送至 [twotheegg@gmail.com](mailto:twotheegg@gmail.com)。请勿在公开 issue 中发送照片、设备标识或其他敏感信息。

For privacy questions and access or deletion requests, email [twotheegg@gmail.com](mailto:twotheegg@gmail.com). Do not post photos, device identifiers, or other sensitive information in a public issue.
