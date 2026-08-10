# BirdPro 隐私政策 / Privacy Policy

生效日期 / Effective date: 2026-08-11

BirdPro 是一款本地优先的鸟类照片整理与识别应用。本政策说明应用在提供照片影集、AI 鸟类识别、识别次数与会员购买功能时如何处理信息。

BirdPro is a local-first bird photo organizer and identification app. This policy explains how information is handled when the app provides its gallery, AI bird identification, recognition-credit, and membership features.

## 1. 我们处理的信息 / Information We Process

- **照片**：只有在你主动选择照片时，BirdPro 才会读取相应内容。加入影集的照片及缩略图保存在应用本地沙盒中。
- **AI 识别请求**：首次在线识别前，BirdPro 会先征求你的明确同意。只有你点击“同意并继续”后，应用才会压缩所选照片，并通过 HTTPS 将其发送至第三方“懂鸟 / HHOLOVE AI”鸟类识别服务（`ai.open.hhodata.com`，由两氢一氧（浙江）数字科技有限公司运营）。同一请求还包含由 Apple `identifierForVendor` 派生的设备标识，因此服务商可以把照片与该设备标识关联；该标识不是你的姓名、电话或 Apple ID。
- **购买信息**：年度会员与终身会员由 Apple StoreKit 处理。BirdPro 读取 Apple 返回并验证的商品和权益状态；应用不会取得你的完整支付卡信息。
- **识别次数与本地设置**：剩余次数、月度领取记录和未完成的本地操作状态保存在设备上的应用存储中。
- **联网校时**：领取月度次数时，应用向 `www.apple.com` 发送不含照片或笔记的 HTTPS HEAD 请求，并读取服务器的 `Date` 响应头，以降低修改设备时间重复领取的风险。该网络请求可能向 Apple 暴露常规网络信息，例如 IP 地址和 User-Agent。

- **Photos**: BirdPro accesses only photos you actively select. Photos added to the gallery and their thumbnails are stored in the app's local sandbox.
- **AI identification requests**: Before the first online identification, BirdPro asks for your explicit consent. Only after you tap “Agree & Continue” does the app compress the selected photo and send it over HTTPS to the third-party HHOLOVE AI (懂鸟) bird-identification service at `ai.open.hhodata.com`, operated by 两氢一氧（浙江）数字科技有限公司. The same request includes an identifier derived from Apple's `identifierForVendor`, so the provider can associate the photo with that device-derived identifier; it is not your name, phone number, or Apple ID.
- **Purchase information**: Annual and lifetime membership purchases are processed by Apple StoreKit. BirdPro reads Apple's verified product and entitlement status; the app does not receive your full payment-card details.
- **Recognition credits and local settings**: Your remaining credits, monthly reward record, and unfinished local-operation state are stored on the device in app storage.
- **Network time verification**: When you claim the monthly reward, the app sends an HTTPS HEAD request containing no photos or notes to `www.apple.com` and reads the server's `Date` header to reduce device-clock abuse. This request may expose ordinary network metadata, such as IP address and User-Agent, to Apple.

## 2. 使用目的 / How Information Is Used

上述信息仅用于提供照片影集、返回鸟类识别结果、维护识别次数、防止月度奖励重复领取、验证会员权益、恢复购买和排查服务故障。BirdPro 不会将照片或设备标识用于定向广告。

The information above is used only to provide the photo gallery, return bird-identification results, maintain recognition credits, prevent duplicate monthly rewards, verify membership, restore purchases, and troubleshoot service failures. BirdPro does not use photos or device identifiers for targeted advertising.

## 3. 第三方服务 / Third-Party Services

在线识别由[懂鸟 / HHOLOVE AI](https://ai.open.hhodata.com/)提供，可查阅其[服务协议](https://ai.open.hhodata.com/AI-agreement.pdf)。AI 识别提供商、Apple StoreKit 与 Apple 网站会依照各自政策处理其收到的信息。照片提交后可能受识别提供商的日志、缓存、安全和合规措施约束；BirdPro 无法控制第三方的全部内部处理。请仅提交你有权处理的照片，且不要在照片中包含不必要的敏感信息。

BirdPro 展示由懂鸟 / HHOLOVE 提供的百科文本时，来源标注为“来源：懂鸟 / HHOLOVE”；该文本依照 [Creative Commons Attribution 4.0 International（CC BY 4.0）](https://creativecommons.org/licenses/by/4.0/)使用。

Online identification is provided by [HHOLOVE AI (懂鸟)](https://ai.open.hhodata.com/); its [service agreement](https://ai.open.hhodata.com/AI-agreement.pdf) is available online. The AI provider, Apple StoreKit, and Apple's website process information they receive under their own policies. Submitted photos may be subject to the identification provider's logging, caching, security, and compliance practices; BirdPro cannot control every aspect of a third party's internal processing. Submit only photos you are entitled to process and avoid unnecessary sensitive information in them.

When BirdPro displays encyclopedia text supplied by HHOLOVE (懂鸟), it is attributed as “Source: HHOLOVE / 懂鸟” and used under the [Creative Commons Attribution 4.0 International license (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/).

## 4. 你的选择与同意 / Your Choice and Consent

在你明确同意前，BirdPro 不会把所选照片或设备派生标识发送给在线识别服务。你可以取消提示；取消后不会进行该次传输，仍可使用不需要在线识别的本地功能。同意版本会保存在本设备的 App 存储中，以便后续由你主动发起的识别继续进行；卸载 App 会清除这项本地记录。

Before you explicitly consent, BirdPro does not send the selected photo or device-derived identifier to the online identification service. You can cancel the notice; that request will not be transmitted, and local features that do not require online identification remain available. The accepted consent version is stored in the app's local storage so later identifications you initiate can proceed; uninstalling the app clears this local record.

## 5. 保存与删除 / Retention and Deletion

影集、识别次数和设置保存在设备本地；卸载应用会清除应用沙盒中的这些本地数据。第三方已经收到的请求数据适用其自身规则；BirdPro 不承诺一个未经服务商公开确认的固定保存期限。如需提出隐私或删除请求，请通过下方联系方式联系我们，并说明与 BirdPro 有关。

Gallery content, recognition credits, and settings are stored locally on the device; uninstalling the app removes this data from the app sandbox. Request data already received by a third party is subject to that provider's practices; BirdPro does not promise a fixed retention period that the provider has not publicly confirmed. To make a privacy or deletion request, contact us below and identify BirdPro in your request.

## 6. 安全与政策更新 / Security and Policy Changes

BirdPro 使用 HTTPS 传输联网请求，并依赖 Apple 的签名交易验证会员权益。任何系统都无法保证绝对安全。功能或数据处理方式发生实质变化时，我们会更新本政策与生效日期。

BirdPro uses HTTPS for network requests and relies on Apple's signed transaction verification for membership entitlements. No system can guarantee absolute security. We will update this policy and its effective date when features or data handling materially change.

## 7. 联系我们 / Contact Us

隐私问题、访问或删除请求请发送至 [twotheegg@gmail.com](mailto:twotheegg@gmail.com)。请勿在公开 issue 中发送照片、设备标识或其他敏感信息。

For privacy questions and access or deletion requests, email [twotheegg@gmail.com](mailto:twotheegg@gmail.com). Do not post photos, device identifiers, or other sensitive information in a public issue.
