---
layout: post
title: Claude GPT Gemini 订阅与海外手机号办理
date: 2026-07-28 08:00:00 +0800
categories: 经验
---

![封面](/assets/images/2026-07-28/cover.webp)

## 1. 前提条件

- 科学上网：最好自建（<https://blog.thomas-yang.com/科学上网/2023/05/20/科学上网之Gost方案v2.html>），
如果使用机场，在后续使用海外 AI 的过程中容易被封号。最好使用美国的 VPS，因为限制更少，也能降低被封号的权重，
新功能能先使用，有些功能甚至只能美国能使用。

## 2. Claude、GPT 与 Gemini 的订阅

订阅 Claude、GPT 与 Gemini 需要解决支付问题，中国大陆的银行卡不支持直接支付，只支持海外的银行卡（如：VISA、万事达…）支付。
注意 ⚠️，国内发行的 VISA、万事达的信用卡和借记卡也是不行的。
但我们身处国内，办理海外的银行卡十分困难，成本很高，门槛极高。
好在天无绝人之路，可以通过第三方途径的变通方法来解决，恰巧 Google Play 支持绑定国内发行的合作卡 VISA（维萨）、MasterCard（万事达）、
美国运通卡、JCB 等这些卡。本文是笔者亲身实践的一种低门槛可行方式：招行万事达借记卡 + Google Play。（看网上不少人反馈：Apple Pay + Apple Store 也可以）

**ℹ️ 此文为抛砖引玉的经验之谈，你可以举一反三订阅其它类似的产品与服务。**

**⚠️ Claude 封大陆用户号的概率极高，没法解封，即使不封号也极易弹 KYC 验证（Persona 或 Portal），
无法通过验证。建议你审慎考虑。**

![海外 AI 曲线订阅总链路](/assets/images/2026-07-28/01-flowchart-ai-subscription-path.webp)

### 2.1 外币支付银行卡办理

在国内办理信用卡还是有一定门槛，尤其是当你处于离职状态或有负债时就办不了，审核直接被拒，根本通不过，
而办理借记卡则几乎没什么门槛，它不看这些。

据我查询了解到，招行刚好有这么一款和万事达合作的借记卡，并且一些线下网点支持办完后马上就能现场领卡（可通过招行 APP 查询哪些网点支持）。

招行的万事达借记卡免年费，在使用时自动按当前汇率进行转换结算（和国内的万事达办事处合作），不用再额外去购汇，
而且在使用后会返还手续费。

### 2.2 绑定银行卡到 Google Play

最简单的方式是直接使用支持 Google Play 的手机（比如我使用的 一加13T，系统自带开关，直接在设置里手动打开即可），
不用再额外去折腾复杂的 Google Play 支持和安装，我以前在其它手机上安装过一次，非常麻烦。

如果手机没有自带的 Google Play，则需要自行去安装 谷歌服务框架、Google Play 服务、Google Play 商店，
你可能还需要借助 APKMirror 等平台，读者可自行到网上去查资料，此处便不再赘言。

你在 Google Play 上填绑定信息时，要填和你银行卡一致的真实信息，方能绑定得上。

**你也可以举一反三的使用 Apple Store 来订阅。**

![办卡与绑定 Google Play 准备流程](/assets/images/2026-07-28/02-flowchart-card-and-gms-setup.webp)

### 2.3 订阅

开启代理。

从 Google Play 上安装 ChatGPT、Gemini 和 Claude。

如果之前没有账号则注册账号，有账号则直接登录。注册时最好不要使用国内邮箱，最好使用谷歌邮箱📮。

登录自己的招行 App，提前转入足够的金额💰（比如，我要订阅一个月的 GPT，价格是 20$，则需提前在招行 App 中转入 140¥）。

打开手机上的 ChatGPT、Gemini 和 Claude 进行订阅，订阅时会自动弹出 Google Play 来进行支付，如果你有多个支付方式，
则需要手动切换到刚绑定的万事达借记卡。

订阅是连续订阅，在订阅到期前可以提前退订（可从 Google Play 上面操作）。如果要连续订阅，
在到期前最好保证卡里的额度充足，避免自动扣费时失败，也是为了降低触发风控封号的风险。

![六步完成 AI 订阅与续费防风控](/assets/images/2026-07-28/03-flowchart-ai-subscribe-steps.webp)

## 3. 海外手机号办理

为什么要办理海外手机号？

因为我之前使用免费的 Codex （现在已统一成 ChatGPT 了）时被要求验证手机号，而我没有海外手机号，
导致我无法验证，无法再使用 Codex 了。所以为了能继续使用，需要办一个海外手机号。

我在国内，那我该怎么办理呢？

无非有两张方式，要么通过购买实体卡，要么使用 eSIM。购买实体卡可以通过淘宝、闲鱼之类的平台从第三方
店主那购买，但卡的类型有限、附价太高，在安全、可靠、可信方面也让人疑虑，而且很多实体卡都被平台清理下架了，
不好搜到（虽然也有一些暗号），价格也涨了。以前有的海外运营商还帮你把卡发到国内（需要较贵的运费和较长的等待时间），
现在基本都不发了，你没法直接购买，可以通过转运公司，但很繁琐，需要付出更多的费用和时间以及不确定性。
那通过 eSIM 呢？苹果手机倒是可以，国内的国产安卓类手机都没法用 eSIM 来添加海外号码。

还有一种方式，可以使用白卡，再通过写卡软件写入 eSIM 手机号。

通过问 AI 和查询 X、油管、V2EX、微博等途径，我找到了最具性价比的手机卡 GiffGaff。

**❗️ GiffGaff 现在也用不了了，因为高性价比，国内大量用户用它来接收验证码来通过海外产品服务的手机号认证，
导致 GiffGaff 官方对国内用户进行封禁打击，即使你通过特别手段办理了，后续也容易被封掉且不退款。**

**此处只是为了记录，你可以举一反三，采用类似的方法办理其它手机号。**

![国内获取海外手机号：4 种路径决策流](/assets/images/2026-07-28/04-flowchart-overseas-phone-options.webp)

### 3.1 操作步骤

- 从电报群「<https://telegram.me/simonlabs>」下载并安装最新的第三方破解版 GiffGaff APP 到手机。
参考教程 <https://simonmy.com/posts/giffgaff-esim-mod-apk.html> 。
**（注意，此方法可能有风险，请审慎参考）**
- 在淘宝等平台购买支持 eUICC 的白卡并插入手机。
- 下载并安装 [EasyEUICC](https://easyeuicc.org/zh-hans) 到手机。
- 注册或登录 GiffGaff APP。
- 首页可以看到 eSIM 标签页，选择它。
- 点击 `Choose your plan`，滑动到底部选择 `I don't want a plan`，完成充值流程。
(**⚠️ 注意：需要每半年主动发一次短信保号**)
- 支付成功后 App 会提示安装 eSIM，点击安装。
- 此时会弹出系统分享面板，激活码就在分享内容中。
- 复制激活码，格式为 `1$xxxx.ondemandconnectivity.com$xxxxxxxxxxx`。
- 打开 EasyEUICC，选择手动输入 eSIM 配置文件，输入 `LPA:`，然后在后面加上刚才复制的激活码，
即 `LPA:1$xxxx.ondemandconnectivity.com$xxxxxxxxxxx`。
（参考教程 <https://blog.ous50.moe/p/euicc-management-explained>）

![eUICC 白卡写入 eSIM 实操流程](/assets/images/2026-07-28/05-flowchart-euicc-esim-steps.webp)

## 4. 参考

- Giffgaff终极方案，90元搞定海外手机号和 AI 订阅验证：<https://www.xiaoming.io/giffgaff>
- Giffgaff eSIM直装版：直接获取eSIM激活码 <https://simonmy.com/posts/giffgaff-esim-mod-apk.html>
- eSIM 使用说明 <http://www.pkl1997.top:4060/archives/2583.html>
- eUICC 管理详解 <https://blog.ous50.moe/p/euicc-management-explained>
