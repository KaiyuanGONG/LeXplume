<p align="center">
  <img src="assets/logo-512.png" alt="LeXplume 的 Semantic Fold 标志" width="88">
</p>

<h1 align="center">LeXplume</h1>

<p align="center"><strong>把遇到的生词，变成记得住的词。</strong></p>

<p align="center">
  读论文、查资料时遇到生词，连同原句一起收下。<br>
  LeXplume 按你的专业领域流式讲清楚它的意思，复习时间交给 FSRS 安排。支持英语和法语。
</p>

<p align="center">
  <a href="https://lexplume.com/#early-access"><img src="https://img.shields.io/static/v1?label=Early%20Access&message=Invite-only&color=584E43&labelColor=F5F0EA&style=flat-square" alt="Early Access: Invite-only"></a>
  <img src="https://img.shields.io/static/v1?label=Storage&message=Local-first&color=2C2925&labelColor=F5F0EA&style=flat-square" alt="Local-first storage">
  <img src="https://img.shields.io/static/v1?label=Review&message=FSRS&color=2C2925&labelColor=F5F0EA&style=flat-square" alt="FSRS spaced repetition">
  <a href="https://lexplume.com"><img src="https://img.shields.io/static/v1?label=Web%20%2F%20PWA&message=EN%20%C2%B7%20FR&color=2C2925&labelColor=F5F0EA&style=flat-square" alt="Web and PWA for English and French"></a>
</p>

<p align="center">
  <a href="https://lexplume.com/capture"><strong>打开网页版</strong></a> ·
  <a href="https://lexplume.com/">官网</a> ·
  <a href="https://lexplume.com/#early-access">申请 Early Access</a> ·
  <a href="PRODUCT.md">产品逻辑</a> ·
  <a href="FAQ.md">常见问题</a> ·
  <a href="README.en.md">English</a> ·
  <a href="README.fr.md">Français</a>
</p>

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/zh/hero-dark.webp">
    <img src="assets/readme/zh/hero-light.webp" alt="电脑上的拾词页：粘贴论文句子、预览整句速译并点选 alignment；手机上的复习卡：翻开后显示释义和原句">
  </picture>
</div>

<p align="center"><sub>真实界面截图 · 演示数据</sub></p>

## 为什么用 LeXplume

| 常见痛点 | LeXplume 解法 |
| --- | --- |
| **查完词就忘，手动做卡打断阅读** | 粘贴文本或截图拍照，需要时先看整句速译预览，点选生词即时显示词义与音标，连同原句一键收下并继续下一句。 |
| **通用词典只列义项，不讲专业语境** | 按你的专业领域和原句流式生成领域讲解，不懂可继续追问；生成后保存在本地，之后离线也能查看。 |
| **背词书脱离材料，学完容易忘** | FSRS 在快忘时安排闪卡、拼写、听写和填句复习，并结合英语/法语双独立词库按需推荐下一批词。 |

## 三步交互演示

### 1. 拾词：原句速译，选词即得词义与音标

粘贴一段英文或法文、上传截图或拍照；可先点「整句速译」对照语境，点选生词后即时补全词义、词性与音标（英语和法语均支持）。收下当前词后可一键继续下一句，不打断连续阅读。

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/zh/demo-capture-dark.gif">
    <img src="assets/readme/zh/demo-capture-light.gif" alt="拾词动图演示：粘贴论文句子、预览整句速译、点选 alignment 后收下并补全音标与释义" width="540">
  </picture>
</div>

### 2. 理解：按专业领域流式讲解

词典释义之外，AI 会结合你的专业领域和原句流式生成讲解，讲清楚这个词在你正在读的材料里指什么。还有疑问可以接着追问，讲解生成后会保存在本机词库中。

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/zh/demo-understand-dark.gif">
    <img src="assets/readme/zh/demo-understand-light.gif" alt="理解动图演示：在单词详情页按生物信息学领域流式生成 alignment 讲解" width="540">
  </picture>
</div>

### 3. 复习：FSRS 主动回忆

FSRS 根据记忆曲线安排下次出现的时间：记得越牢，间隔越长。除了翻卡，还有拼写、听写和填句练习，评分后直接进入下一张。

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/readme/zh/demo-review-dark.gif">
    <img src="assets/readme/zh/demo-review-light.gif" alt="复习动图演示：翻开复习卡查看原句和释义，选择记忆评分后进入下一张" width="540">
  </picture>
</div>

<details>
<summary>查看静态三步对比图（拾词 · 理解 · 复习）</summary>

<img src="assets/readme/zh/steps.webp" alt="拾词、理解、复习三个步骤的真实界面：收下 alignment、按生物信息学生成讲解、在复习卡上评分">

</details>

## 同一个词，换个学科就换了意思

通用词典给出常见释义，放回原句和学科才知道它在这里指什么。同一个 `alignment`，在生物信息学里可以指**序列比对**，在机器学习里可以指**模型对齐**。保存的讲解也能离线重看。

<img src="assets/readme/zh/domain.webp" alt="alignment 的两份领域讲解：生物信息学里是序列比对，机器学习里是模型对齐">

## 顺着你收下的词，往下学

- **按词库推荐下一批词。** 参考你的专业领域、已收录词汇和最近易忘的词，一次推荐 5 个尚未收录的词，可选基础、进阶、高级三档难度。点击「收录」才会加入词库。
- **英语和法语，分开学。** 在设置里开启法语后，两种语言各自拥有独立词库、复习队列与单词音标/释义补全，推荐也跟随当前学习语言。单次复习只练一种语言；关闭法语只会隐藏法语词，不会删除。

<img src="assets/readme/zh/grow.webp" alt="手机上的三个界面：按词库推荐的新词、英语词库、带 FR 标记的法语词库">

## 快速上手与使用边界

<details>
<summary>30 秒上手</summary>

1. 打开 [lexplume.com](https://lexplume.com)，无需注册即可直接使用本地功能，也可安装到电脑或手机桌面（PWA）。
2. 在拾词页粘贴文章段落或上传截图/拍照，需要时开启整句速译预览，点选生词即时查看词义与音标后收下，一键继续下一句。
3. 在设置里填入你的专业领域，按需体验流式领域讲解，并每天用 FSRS 完成闪卡、拼写、听写或填句复习。

</details>

<details>
<summary>云端 AI 与 BYOK 选择</summary>

- **不用 AI 也能完整学习**：拾词、本地词库管理、JSON 备份与 FSRS 复习全部不依赖 AI。
- **云端 AI（Early Access 账号）**：云端 AI 对已授权的受邀账号单独开通（整句速译、流式领域讲解、追问、词条补全与推荐），每日设有用量上限。
- **自带 API Key（BYOK）**：可在设置中填入你自己的兼容 AI 密钥，并一键测试连接。密钥仅保存在当前设备浏览器本地，不会同步、也不会写进导出文件；浏览器直连时只发给你选择的 AI 服务商。

</details>

<details>
<summary>本地优先与隐私边界</summary>

- **数据默认留在本地**：采用本地优先（local-first）架构，词库与复习记录默认保存在当前设备浏览器存储中，可随时导出 JSON 备份或恢复。
- **离线可用**：安装后，文本拾词、词库浏览与复习均支持离线；AI 功能、云同步、在线词典和首次下载识图文件需要联网。
- **可选云同步**：Early Access 账号可在电脑和手机之间镜像同步受支持的记录；本地数据与云端账号各自独立。
- **最小化发送**：启用 AI 前请阅读[隐私政策](https://lexplume.com/privacy)。AI 仅接收完成当前操作所需的最小内容。

</details>

## Early Access

现在就能用，Early Access 期间免费。本地功能无需账号。受邀账号可开启云同步。云端 AI 单独开通，每天有用量上限。

- 账号目前采用邀请制（invite-only），仅限年满 18 岁（18+）的个人学习者。
- 在 [官网](https://lexplume.com/#early-access) 留下邮箱即可申请。申请不会创建账号或自动发送确认邮件。
- 目前没有付费套餐。之后如何定价还没有确定，所以不承诺永久免费。

## 现在的状态

- [网页版](https://lexplume.com/capture) 1.0.0 可以直接使用，也可以安装成应用；支持整句速译预览、流式领域讲解、英/法选词即时出词义与音标，以及拾词后一键继续下一句。
- Android 版还在准备中，尚未上架。公开注册和付费尚未开放。
- 目前不在中国大陆推广，也不提供针对中国大陆的支持。
- 后续方向见 [ROADMAP.md](ROADMAP.md)，版本记录见 [RELEASE_NOTES.md](RELEASE_NOTES.md)。

## 更多

[产品与设计逻辑](PRODUCT.md) · [常见问题](FAQ.md) · [隐私政策](https://lexplume.com/privacy) · [支持](SUPPORT.md) · [安全问题](SECURITY.md) · [反馈方式](CONTRIBUTING.md)

## 关于这个仓库

这是 LeXplume 的公开产品信息仓库，包含产品说明、发布说明、支持资料和获批的截图素材。它不包含应用源代码，源代码保持私有（private）。公开这些文件不授予 LeXplume 应用、名称、视觉资产或源代码的使用许可，详见 [NOTICE.md](NOTICE.md)。

不涉及个人信息的产品建议，可以用 Issue 表单提交；账号问题请发邮件到 [support@lexplume.com](mailto:support@lexplume.com)；安全问题请按 [SECURITY.md](SECURITY.md) 私下报告。
