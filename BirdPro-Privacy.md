# 观鸟影集隐私政策 / Birding Album Privacy Policy

生效日期 / Effective date: 2026-09-01

观鸟影集是一款本地优先的鸟类照片整理与识别应用，并提供默认关闭的可选 iCloud 照片同步。本政策说明应用在提供照片影集、iCloud 同步、AI 鸟类识别、鸟类百科翻译、识别次数与会员购买功能时如何处理信息。

Birding Album is a local-first bird photo organizer and identification app with optional iCloud photo sync that is off by default. This policy explains how information is handled when the app provides its gallery, iCloud sync, AI bird identification, bird-encyclopedia translation, recognition-credit, and membership features.

> **当前服务状态 / Current service status:** 本政策对应的 Release 配置已启用在线鸟类识别。只有你主动选择照片、明确同意传输并发起识别后，App 才会把压缩后的照片和设备派生标识通过 HTTPS 直接发送给懂鸟 / HHOLOVE AI；取消同意不会发送该次数据。 / The Release configuration covered by this policy enables online bird identification. Only after you deliberately select a photo, explicitly consent, and start identification does the app send the compressed photo and a device-derived identifier directly to HHOLOVE AI over HTTPS. Cancelling consent sends neither item for that request.

公开页面 / Public page: https://github.com/SiMaJiaoTou/BirdingJournal/blob/main/BirdPro-Privacy.md

## 1. 我们处理的信息 / Information We Process

- **照片**：只有在你主动选择照片时，观鸟影集才会读取相应内容。加入影集的照片及缩略图首先保存在应用本地沙盒中。
- **可选 iCloud 同步**：iCloud 照片同步默认关闭。你在“我的”中开启后，观鸟影集会将影集照片、缩略图、鸟种或自定义鸟名、封面等编辑信息以及删除状态存入当前 Apple 账户的私有 CloudKit 数据库。只有使用同一 Apple 账户且分别在各设备开启此开关的设备才会参与同步；这些数据会占用该账户的 iCloud 存储空间。
- **AI 识别请求**：首次在线识别前，观鸟影集会先征求你的明确同意。只有你点击“同意并继续”并主动发起识别后，应用才会压缩所选照片，并通过 HTTPS 将其直接发送至第三方“懂鸟 / HHOLOVE AI”鸟类识别服务（`ai.open.hhodata.com`，由两氢一氧（浙江）数字科技有限公司运营）。同一请求还包含由 Apple `identifierForVendor` 派生的设备标识，因此服务商可以把照片与该设备标识关联；该标识不是你的姓名、电话或 Apple ID。
- **英文百科翻译**：当你把应用语言设为英文并显示已识别鸟种或打开鸟类详情时，观鸟影集会通过 HTTPS 将该鸟种的内置中文百科文本、英文名与学名发送至火山引擎 Ark（`ark.cn-beijing.volces.com`）生成英文译文。翻译请求不包含你选择的照片、照片笔记或设备标识；译文会缓存在本设备，以减少重复请求。
- **购买信息**：年度会员与终身会员由 Apple StoreKit 处理。观鸟影集读取 Apple 返回并验证的商品和权益状态；应用不会取得你的完整支付卡信息。
- **识别次数与本地设置**：剩余次数、月度领取记录和未完成的本地操作状态保存在设备上的应用存储中。
- **联网校时**：领取月度次数时，应用向 `www.apple.com` 发送不含照片或笔记的 HTTPS HEAD 请求，并读取服务器的 `Date` 响应头，以降低修改设备时间重复领取的风险。该网络请求可能向 Apple 暴露常规网络信息，例如 IP 地址和 User-Agent。

- **Photos**: Birding Album accesses only photos you actively select. Photos added to the gallery and their thumbnails are first stored in the app's local sandbox.
- **Optional iCloud sync**: iCloud photo sync is off by default. After you turn it on under Me, Birding Album stores gallery photos, thumbnails, bird species or custom bird names, cover and other edit information, and deletion state in the private CloudKit database of the current Apple Account. Sync occurs only between devices using the same Apple Account where the switch is separately enabled, and the data counts against that account's iCloud storage quota.
- **AI identification requests**: Birding Album asks for your explicit consent before the first online-identification request. Only after you tap “Agree & Continue” and deliberately start identification does the app compress the selected photo and send it directly over HTTPS to the third-party HHOLOVE AI (懂鸟) bird-identification service at `ai.open.hhodata.com`, operated by 两氢一氧（浙江）数字科技有限公司. The same request includes an identifier derived from Apple's `identifierForVendor`, so the provider can associate the photo with that device-derived identifier; it is not your name, phone number, or Apple ID.
- **English encyclopedia translation**: When you set the app language to English and an identified species is shown or you open bird details, Birding Album sends that species' bundled Chinese encyclopedia text, English name, and scientific name over HTTPS to Volcano Engine Ark (`ark.cn-beijing.volces.com`) to generate an English translation. Translation requests do not contain your selected photos, photo notes, or device identifier. Translations are cached on your device to reduce repeat requests.
- **Purchase information**: Annual and lifetime membership purchases are processed by Apple StoreKit. Birding Album reads Apple's verified product and entitlement status; the app does not receive your full payment-card details.
- **Recognition credits and local settings**: Your remaining credits, monthly reward record, and unfinished local-operation state are stored on the device in app storage.
- **Network time verification**: When you claim the monthly reward, the app sends an HTTPS HEAD request containing no photos or notes to `www.apple.com` and reads the server's `Date` header to reduce device-clock abuse. This request may expose ordinary network metadata, such as IP address and User-Agent, to Apple.

## 2. 使用目的 / How Information Is Used

观鸟影集将上述信息用于提供照片影集、在你开启后对账同一 Apple 账户各设备上的影集内容、返回鸟类识别结果与英文百科译文、维护识别次数、防止月度奖励重复领取、验证会员权益、恢复购买和排查服务故障。观鸟影集不会将照片或设备标识用于定向广告。懂鸟 / HHOLOVE 与火山引擎会依照各自条款和隐私政策处理其收到的信息。

Birding Album uses the information above to provide the photo gallery, reconcile gallery content across devices using the same Apple Account after you enable sync, return bird-identification results and English encyclopedia translations, maintain recognition credits, prevent duplicate monthly rewards, verify membership, restore purchases, and troubleshoot service failures. Birding Album does not use photos or device identifiers for targeted advertising. HHOLOVE and Volcano Engine process the information they receive under their respective terms and privacy policies.

## 3. 第三方服务 / Third-Party Services

在线识别由[懂鸟 / HHOLOVE AI](https://ai.open.hhodata.com/)直接提供，可查阅其[服务协议](https://ai.open.hhodata.com/AI-agreement.pdf)。该协议说明，服务商可能将收到的信息用于改善服务与用户体验、交由关联公司依照其隐私政策处理，并在法律、安全、学术研究或公共利益等协议列明的情形下披露。AI 识别提供商、Apple StoreKit 与 Apple 网站会依照各自政策处理其收到的信息。照片提交后可能受识别提供商的日志、缓存、安全和合规措施约束；观鸟影集无法控制第三方的全部内部处理，也不承诺服务商固定的保存期限或自动删除结果。请仅提交你有权处理的照片，且不要在照片中包含不必要的敏感信息。

可选照片同步使用 Apple iCloud 的 CloudKit 私有数据库。Apple 会依照其自身条款与隐私政策处理 iCloud 数据；观鸟影集不会要求或取得你的 Apple 账户密码。iCloud 可用性、存储配额和账户设置由 Apple 管理。

观鸟影集展示由懂鸟 / HHOLOVE 提供的百科文本时，来源标注为“来源：懂鸟 / HHOLOVE”；该文本依照 [Creative Commons Attribution 4.0 International（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/)使用。

英文模式下，内置百科文本的机器翻译由火山引擎 Ark（`ark.cn-beijing.volces.com`）提供。服务商可能记录常规网络元数据和请求内容，并依照其自身条款与隐私政策处理这些信息。

Online identification is provided directly by [HHOLOVE AI (懂鸟)](https://ai.open.hhodata.com/); its [service agreement](https://ai.open.hhodata.com/AI-agreement.pdf) is available online. The agreement states that the provider may use received information to improve its services and user experience, provide it to affiliates for handling under its privacy policy, and disclose it in circumstances described in the agreement, including legal, security, academic-research, or public-interest grounds. The AI provider, Apple StoreKit, and Apple's website process information they receive under their own policies. Submitted photos may be subject to the identification provider's logging, caching, security, and compliance practices; Birding Album cannot control every aspect of a third party's internal processing and does not promise a fixed provider retention period or automatic provider deletion. Submit only photos you are entitled to process and avoid unnecessary sensitive information in them.

Optional photo sync uses the private CloudKit database provided by Apple iCloud. Apple processes iCloud data under its own terms and privacy policy; Birding Album does not request or receive your Apple Account password. Apple manages iCloud availability, storage quotas, and account settings.

When Birding Album displays encyclopedia text supplied by HHOLOVE (懂鸟), it is attributed as “Source: HHOLOVE / 懂鸟” and used under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

In English mode, machine translation of the bundled encyclopedia text is provided by Volcano Engine Ark (`ark.cn-beijing.volces.com`). The provider may log ordinary network metadata and request content and processes that information under its own terms and privacy policy.

## 4. 你的选择与同意 / Your Choice and Consent

在你明确同意前，观鸟影集不会把所选照片或设备派生标识发送给在线识别服务。你可以取消提示；取消后不会进行该次传输，仍可使用不需要在线识别的本地功能。同意版本会保存在本设备的 App 存储中，以便后续由你主动发起的识别继续进行。你可以在“我的”→“会员与无限识别”→“隐私选择”中撤回同意；撤回后，下次在线识别前会再次征求同意。

iCloud 照片同步与在线识别同意彼此独立。同步开关默认关闭并按设备保存；每台设备都需要单独开启。关闭开关只会停止该设备后续的 iCloud 对账，不会删除本机或 iCloud 中已有的任何副本。检测到 Apple 账户退出或切换时，观鸟影集会暂停同步，并在为新账户继续同步前要求你重新确认，不会静默把上一账户的影集上传到新账户。

Before you explicitly consent, Birding Album does not send the selected photo or device-derived identifier to the online identification service. You can cancel the notice; that request will not be transmitted, and local features that do not require online identification remain available. The accepted consent version is stored in the app's local storage so later identifications you initiate can proceed. You can withdraw consent under **Me → Membership & Unlimited Identification → Privacy Choices**; Birding Album will ask again before the next online identification.

iCloud photo sync is separate from online-identification consent. The sync switch is off by default and stored per device, so it must be enabled separately on each device. Turning it off only stops future iCloud reconciliation on that device; it does not delete any existing local or iCloud copy. If Birding Album detects an Apple Account sign-out or switch, it pauses sync and requires confirmation before syncing with the new account; it does not silently upload the previous account's gallery to the new account.

## 5. 保存与删除 / Retention and Deletion

影集、识别次数、设置和已生成的百科译文缓存会保存在设备本地。开启 iCloud 同步后，影集照片、缩略图、鸟种与编辑信息及删除状态还会保存在用户的私有 CloudKit 数据库中；百科译文缓存不会同步到 iCloud。同步开启且 Apple 账户可用时，在 App 内删除照片会把该删除操作同步到 iCloud 和其他已开启同步的同账户设备。关闭同步不会删除任何副本；卸载 App 或仅清除本机数据也不会自动删除 iCloud 中已同步的内容。若要删除云端照片，请在同步开启且账户可用时于 App 内删除相应照片。

你可以在“隐私选择”中通过两步确认清除本机数据。App 会先关闭并忘记本设备的 iCloud 同步选择，再清除本机影集照片与缩略图、旧识别额度记录与未完成额度操作、本地设置、在线识别同意以及内存和持久化百科翻译缓存；旧额度记录删除后，App 按新安装状态显示初始可用次数。该操作不会创建或发送新的 CloudKit 删除标记，也不会删除已同步的云端副本；重新开启同步时云端副本可能再次下载。App Store 购买记录由 Apple 管理，不会随本机数据一并删除。第三方已经收到的请求数据适用其自身规则，且懂鸟 / HHOLOVE 的公开协议未给出观鸟影集可执行的自动删除接口或固定保存期限；“隐私选择”提供邮件请求入口，由我们联系服务商处理，但在服务商明确确认前不代表第三方删除已经完成。

Gallery content, recognition credits, settings, and generated encyclopedia-translation cache are stored locally on the device. After iCloud sync is enabled, gallery photos, thumbnails, species and edit information, and deletion state are also stored in the user's private CloudKit database; the translation cache is not synchronized to iCloud. While sync is enabled and the Apple Account is available, deleting a photo in the app synchronizes that deletion to iCloud and to other devices on the same account where sync is enabled. Turning sync off does not delete any copy; uninstalling the app or clearing only on-device data also does not automatically delete content already synchronized to iCloud. To delete a cloud photo, delete that photo in the app while sync is enabled and the account is available.

Privacy Choices provides a two-step on-device clearing flow. The app first disables and forgets this device's iCloud sync choice, then clears local gallery photos and thumbnails, the old recognition-credit ledger and unfinished credit operations, local settings, online-identification consent, and in-memory and persistent encyclopedia-translation cache. After the old ledger is removed, the app displays the fresh-install initial allowance. This action creates or sends no new CloudKit deletion marker and does not delete synchronized cloud copies; cloud copies may download again if sync is re-enabled. App Store purchase records are managed by Apple and are not deleted with on-device Birding Album data. Request data already received by a third party is subject to that provider's practices, and HHOLOVE's public agreement does not provide Birding Album with an automatic deletion interface or a fixed retention period. Privacy Choices provides an email request link so we can coordinate with the provider, but third-party deletion is not complete until the provider explicitly confirms it.

## 6. 安全与政策更新 / Security and Policy Changes

观鸟影集使用 HTTPS 传输联网请求，使用 Apple CloudKit 提供可选的私有 iCloud 同步，并依赖 Apple 的签名交易验证会员权益。任何系统都无法保证绝对安全。功能或数据处理方式发生实质变化时，我们会更新本政策与生效日期。

App 的使用同时受 [Apple 标准最终用户许可协议（EULA）](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/)约束。

Birding Album uses HTTPS for network requests, uses Apple CloudKit for optional private iCloud sync, and relies on Apple's signed transaction verification for membership entitlements. No system can guarantee absolute security. We will update this policy and its effective date when features or data handling materially change.

Use of the app is also governed by the [Apple Standard End User License Agreement (EULA)](https://www.apple.com/legal/internet-services/itunes/dev/stdeula/).

## 7. 联系我们 / Contact Us

隐私问题、访问或删除请求请发送至 [twotheegg@gmail.com](mailto:twotheegg@gmail.com)。请勿在公开 issue 中发送照片、设备标识或其他敏感信息。

For privacy questions and access or deletion requests, email [twotheegg@gmail.com](mailto:twotheegg@gmail.com). Do not post photos, device identifiers, or other sensitive information in a public issue.
