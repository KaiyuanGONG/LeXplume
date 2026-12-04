<p align="center">
  <img src="assets/logo-512.png" alt="LeXplume 的 Semantic Fold 标志" width="88">
</p>

<h1 align="center">LeXplume</h1>

<p align="center"><strong>把遇到的生词，变成记得住的词。</strong></p>

<p align="center">
  读论文、查资料，或在法语环境里遇到生词，连同原句一起拾取。<br>
  AI 按你的学科讲解词义，FSRS 按你的熟悉程度安排复习。
</p>

<p align="center">
  <a href="https://lexplume.com/capture"><strong>打开网页版</strong></a> ·
  <a href="https://lexplume.com/">官网</a> ·
  <a href="https://lexplume.com/#early-access">申请 Early Access</a> ·
  <a href="FAQ.md">常见问题</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.fr.md">Français</a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/readme/zh/hero-dark.webp">
  <img src="assets/readme/zh/hero-light.webp" alt="电脑上的拾词页：粘贴论文里的一句话并点选 alignment；手机上的复习卡：翻开后显示释义和原句">
</picture>

<p align="center"><sub>真实界面截图 · 演示数据</sub></p>

## 三步，把一个生词变成你的词

<img src="assets/readme/zh/steps.webp" alt="拾词、理解、复习三个步骤的真实界面：收下 alignment、按生物信息学生成讲解、在复习卡上评分">

1. **拾词 · 连原句一起收下。** 粘贴文字，或从截图、照片里识别生词。原句和你标注的来源一起入库。
2. **理解 · 按你的学科讲透。** AI 结合原句和你的学科解释词义。讲解会随词存下，随时重看，有疑问也能接着追问。
3. **复习 · 在快忘时再练一次。** FSRS 根据每次回忆的表现调整间隔。用闪卡、拼写、听写或填句复习。

## 同一个词，换个学科就换了意思

通用词典给出常见释义，放回原句和学科才知道它在这里指什么。同一个 `alignment`，在生物信息学里可以指**序列比对**，在机器学习里可以指**模型对齐**。保存的讲解也能离线重看。

<img src="assets/readme/zh/domain.webp" alt="alignment 的两份领域讲解：生物信息学里是序列比对，机器学习里是模型对齐">

## 顺着你收下的词，往下学

- **按你的词库推荐新词。** 根据你的学科、已收录的词和最近记不牢的词，每次最多推荐 5 个词库里没有的新词。难度可选基础、进阶或高级。点「收录」才会入库。
- **英语和法语，分开学。** 在设置里打开法语后，两种语言各有自己的词库和复习队列，推荐也跟着当前语言走。一次复习只练一种语言；关掉法语只会隐藏法语词，不会删除。

<img src="assets/readme/zh/grow.webp" alt="手机上的三个界面：按词库推荐的新词、英语词库、带 FR 标记的法语词库">

## 在哪都能用，数据留在你手里

| | |
| --- | --- |
| **电脑拾词，手机复习** | 网页版在电脑和手机上都能用，也可以安装到手机桌面。受邀的 Early Access 账号可开启跨设备同步。 |
| **离线也能复习** | 安装后，离线也能拾取文本生词、查看词库和复习。AI、同步和在线词典需要联网。 |
| **数据默认存在本机** | 本地优先（local-first）：词库保存在你的设备上，随时可以导出 JSON 备份。 |
| **自带 API Key** | 你自己的 AI 密钥只存在本机，不会同步，也不会写进导出文件；浏览器直连时只发给你选择的 AI 服务商。 |
| **AI 不是必需的** | 不用 AI 也可以拾词、管理词库和复习。 |

启用 AI 功能前，请阅读[隐私政策](https://lexplume.com/privacy)。AI 只会收到完成当前操作所需的内容。

## Early Access

现在就能用，Early Access 期间免费。本地功能无需账号。受邀账号可开启云同步。云端 AI 单独开通，每天有用量上限。

- 账号目前采用邀请制（invite-only），仅限年满 18 岁（18+）的个人学习者。
- 在 [官网](https://lexplume.com/#early-access) 留下邮箱即可申请。申请不会创建账号或自动发送确认邮件。
- 目前没有付费套餐。之后如何定价还没有确定，所以不承诺永久免费。

## 现在的状态

- [网页版](https://lexplume.com/capture) 1.0.0 可以直接使用，也可以安装成应用。
- Android 版还在准备中，尚未上架。公开注册和付费尚未开放。
- 已知问题：法语词的 AI 补全能生成词性、法语释义和中文短释义，但还不能生成音标（IPA）。
- 目前不在中国大陆推广，也不提供针对中国大陆的支持。
- 后续方向见 [ROADMAP.md](ROADMAP.md)，版本记录见 [RELEASE_NOTES.md](RELEASE_NOTES.md)。

## 更多

[产品与设计逻辑](PRODUCT.md) · [常见问题](FAQ.md) · [隐私政策](https://lexplume.com/privacy) · [支持](SUPPORT.md) · [安全问题](SECURITY.md) · [反馈方式](CONTRIBUTING.md)

## 关于这个仓库

这是 LeXplume 的公开产品信息仓库，包含产品说明、发布说明、支持资料和获批的截图素材。它不包含应用源代码，源代码保持私有（private）。公开这些文件不授予 LeXplume 应用、名称、视觉资产或源代码的使用许可，详见 [NOTICE.md](NOTICE.md)。

不涉及个人信息的产品建议，可以用 Issue 表单提交；账号问题请发邮件到 [support@lexplume.com](mailto:support@lexplume.com)；安全问题请按 [SECURITY.md](SECURITY.md) 私下报告。
