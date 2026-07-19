# 🌐 Awesome Free API

> 精选国内可直接使用的免费 API 合集，不用翻墙，不用美国银行卡，没有隐藏陷阱。
>
> 每个分类精选最佳 API，标注限制条件，提供替代方案。

**🇨🇳 中文版** | [**🇺🇸 English**](./README.md)

---

## 为什么需要这个列表？

[public-apis](https://github.com/public-apis/public-apis) 有 448k 星标和 1400+ 个 API。但它们大多：

- 需要美国/欧洲银行卡才能注册
- 在国内被墙或速度极慢
- 没有中文文档
- 早已停更但没人标注

这个列表解决了以上所有问题。这里的每个 API 都满足：

1. **国内可直接访问**，不需要 VPN
2. **有真正的免费额度**（不是 7 天试用）
3. **2026 年仍然有效**
4. **标注了真实限制**，区域限制、银行卡要求、频率限制一目了然

## 如何阅读这个列表

| 符号 | 含义 |
|------|------|
| ⭐ | 该分类的首选推荐 |
| ✅ | 无需银行卡，无需翻墙，开箱即用 |
| ⚠️ | 有一定限制（区域、频率、银行卡），请看说明 |
| ❌ | 有免费层但限制较大 |
| 🔑 | 需要申请 API Key |
| 🌐 | 无需认证 |

每个分类包含：
- **首选推荐**，最先试这个
- **限制说明**，官网上不会告诉你的那些事
- **替代方案**，按可用性排序

---

## 目录

- [AI & 大模型](#ai--大模型)
- [天气](#天气)
- [地图 & 定位](#地图--定位)
- [翻译](#翻译)
- [短信 & 验证码](#短信--验证码)
- [邮件](#邮件)
- [OCR & 图像识别](#ocr--图像识别)
- [支付](#支付)
- [搜索](#搜索)
- [金融 & 加密货币](#金融--加密货币)
- [存储 & CDN](#存储--cdn)
- [新闻 & 媒体](#新闻--媒体)
- [社交媒体](#社交媒体)
- [政务 & 开放数据](#政务--开放数据)
- [开发工具](#开发工具)
- [娱乐](#娱乐)
- [交通](#交通)
- [健康 & 科学](#健康--科学)
- [身份认证](#身份认证)
- [效率工具](#效率工具)

---

## AI & 大模型

### ⭐ 首选推荐：SiliconFlow（硅基流动）

| | |
|---|---|
| **网址** | https://siliconflow.cn |
| **认证** | 🔑 API Key（手机号注册） |
| **免费额度** | 注册送 ¥14 + 大量免费开源模型 |
| **支持模型** | Qwen、DeepSeek、GLM、Llama、Mistral 等 |
| **限制** | ⚠️ 免费层有频率限制；部分模型需要实名认证 |
| **OpenAI 兼容** | ✅ 是 |
| **国内访问** | ✅ 直连，无需翻墙 |

国内开发者的最佳起点。OpenAI 兼容接口，几十个免费模型，手机号注册即可，不需要银行卡。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [智谱 AI（Z.ai）](https://open.bigmodel.cn) | GLM-4-Flash 永久免费，注册送 500 万 tokens | ❌ 不需要 | ✅ | GLM 系列，OpenAI 兼容 |
| [Google AI Studio（Gemini）](https://aistudio.google.com) | Gemini Flash: 每天 1500 次，Pro: 每天 25 次 | ❌ 不需要 | ⚠️ 注册需翻墙，API 后续可用 | Flash 支持 100 万 token 上下文 |
| [Groq](https://groq.com) | 每分钟 30 次，速度极快（~500 token/秒） | ❌ 不需要 | ⚠️ API 可用但官网需翻墙 | Llama、Mixtral、Gemma |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) | 永久免费，每天 10000 次请求 | ❌ 不需要 | ✅ | Llama、Mistral、Stable Diffusion |
| [DeepSeek](https://platform.deepseek.com) | 注册赠送免费额度 | ❌ 不需要 | ✅ | DeepSeek-V3，编程能力强 |
| [通义千问（百炼）](https://bailian.console.aliyun.com) | 注册送 7000 万 tokens | ❌ 不需要 | ✅ | Qwen 系列，阿里云 |
| [Moonshot（Kimi）](https://platform.moonshot.cn) | 免费层有频率限制 | ❌ 不需要 | ✅ | 超长上下文（200K） |
| [百度文心（千帆）](https://qianfan.baidubce.com) | ERNIE Speed 和 Lite 免费 | ❌ 不需要 | ✅ | 需实名认证 |
| [讯飞星火](https://xinghuo.xfyun.cn) | Spark Lite 永久免费 | ❌ 不需要 | ✅ | 需实名认证 |
| [腾讯混元](https://cloud.tencent.com/product/hunyuan) | 免费 100 万 tokens，有效期 1 年 | ❌ 不需要 | ✅ | 腾讯云账号 |
| [OpenRouter](https://openrouter.ai) | 免费模型（:free 后缀），每天 50 次 | ❌ 不需要 | ⚠️ 官网需翻墙 | 300+ 模型，一个 API Key |
| [Mistral](https://console.mistral.ai) | Mistral Small + Codestral 免费层 | ❌ 不需要 | ⚠️ 需翻墙 | 欧洲公司，OpenAI 兼容 |
| [Cerebras](https://cerebras.ai) | 每天 100 万 tokens 免费 | ❌ 不需要 | ⚠️ 需翻墙 | 最快推理速度（gpt-oss-120b） |
| [Coze（扣子）](https://www.coze.cn) | 免费层额度慷慨 | ❌ 不需要 | ✅ | 字节跳动，Bot 构建 + API |

---

## 天气

### ⭐ 首选推荐：Open-Meteo

| | |
|---|---|
| **网址** | https://open-meteo.com |
| **认证** | 🌐 无需认证 |
| **免费额度** | 每天 10000 次请求，永久免费 |
| **限制** | ✅ 非商业用途无限制 |
| **国内访问** | ✅ 直连 |

不需要 API Key，不需要注册，直接调用 URL。全球覆盖包含所有中国城市。商业用途需要付费授权。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [和风天气](https://dev.qweather.com) | 每天 1000 次免费调用 | ❌ 不需要 | ✅ | 最适合中国城市，中文文档完善 |
| [中央气象台](http://www.nmc.cn) | 免费，非官方 | 🌐 无需认证 | ✅ | 官方数据但无正式 API 文档 |
| [wttr.in](https://wttr.in) | 无限，无需认证 | 🌐 无 | ✅ | 纯文本天气，适合命令行 |
| [Weatherstack](https://weatherstack.com) | 每月 250 次 | ⚠️ 免费层也需绑卡 | ✅ | 免费层速度较慢 |
| [OpenWeatherMap](https://openweathermap.org) | 每分钟 60 次，每月 100 万次 | ❌ 不需要 | ⚠️ 国内速度慢 | 全球最流行 |

---

## 地图 & 定位

### ⭐ 首选推荐：高德地图

| | |
|---|---|
| **网址** | https://lbs.amap.com |
| **认证** | 🔑 API Key |
| **免费额度** | 个人使用非常慷慨 |
| **限制** | ⚠️ 商业用途需要付费；不同服务有不同的每日配额 |
| **国内访问** | ✅ 原生支持 |

国内最好的地图 API。详细的 POI 数据、路线规划、地理编码、静态地图。中文文档非常完善。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [百度地图](https://lbsyun.baidu.com) | 慷慨的免费层 | ❌ 不需要 | ✅ | 中文地址解析优秀 |
| [腾讯地图](https://lbs.qq.com) | 个人免费 | ❌ 不需要 | ✅ | 适合微信小程序 |
| [IP-API](https://ip-api.com) | 每分钟 45 次，无需 Key | 🌐 无需认证 | ✅ | IP 定位，不需要注册 |
| [IPinfo](https://ipinfo.io) | 每月 50000 次 | ❌ 不需要 | ✅ | IP 数据质量高 |
| [Nominatim (OpenStreetMap)](https://nominatim.openstreetmap.org) | 每秒 1 次，无需 Key | 🌐 无需认证 | ✅ | 全球，社区维护 |

---

## 翻译

### ⭐ 首选推荐：百度翻译

| | |
|---|---|
| **网址** | https://fanyi-api.baidu.com |
| **认证** | 🔑 API Key（appid + secret） |
| **免费额度** | 标准版免费不限量，QPS 1-10 |
| **限制** | ✅ 标准版基本够用 |
| **国内访问** | ✅ 直连 |

国内翻译 API 的最佳选择。中英互译质量高，接入简单。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [DeepL](https://deepl.com/pro-api) | 每月 50 万字符 | ❌ 不需要 | ⚠️ API 可用但注册可能需翻墙 | 翻译质量最高 |
| [有道翻译](https://ai.youdao.com) | 免费试用额度 | ❌ 不需要 | ✅ | 中英互译效果好 |
| [腾讯翻译君](https://cloud.tencent.com/product/tmt) | 每月 500 万字符免费 | ❌ 不需要 | ✅ | 腾讯，与微信集成好 |
| [Google Translate](https://cloud.google.com/translate) | 每月 50 万字符 | ❌ 不需要 | ❌ 需翻墙 | 质量最高但被墙 |
| [MyMemory](https://mymemory.translated.net/api/) | 每天 5000 字符 | 🌐 无需认证 | ✅ | 不需要注册 |
| [LibreTranslate](https://libretranslate.com) | 有免费层 | ❌ 不需要 | ✅ | 开源，可自部署 |

---

## 短信 & 验证码

### ⭐ 首选推荐：阿里云短信

| | |
|---|---|
| **网址** | https://dy.aliyun.com |
| **认证** | 🔑 AccessKey |
| **免费额度** | 新用户 100 条免费短信 |
| **限制** | ⚠️ 需企业实名认证；短信内容需模板审核 |
| **国内访问** | ✅ 原生 |

国内短信 API 属于标准化的云服务，按需选择即可。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [腾讯云短信](https://cloud.tencent.com/product/sms) | 新用户 100 条免费 | ❌ 不需要 | ✅ | 适合微信生态 |
| [华为云短信](https://www.huaweicloud.com/product/msgsms.html) | 免费试用 | ❌ 不需要 | ✅ | 到达率高 |
| [Twilio](https://twilio.com) | 试用赠金 $15 | ⚠️ 完整功能需美国银行卡 | ⚠️ 可用但国内速度慢 | 全球标杆 |
| [MessageBird](https://messagebird.com) | 免费试用 | ⚠️ 完整功能需绑卡 | ⚠️ 国内速度慢 | Twilio 的欧洲替代 |

---

## 邮件

### ⭐ 首选推荐：阿里云邮件推送

| | |
|---|---|
| **网址** | https://dm.console.aliyun.com |
| **认证** | 🔑 AccessKey |
| **免费额度** | 新用户每天 200 封免费 |
| **限制** | ⚠️ 需域名所有权验证 |
| **国内访问** | ✅ 原生 |

国内域名事务邮件的最佳选择。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [Resend](https://resend.com) | 每月 3000 封，每天 100 封 | ❌ 不需要 | ⚠️ API 可用，控制台可能慢 | 开发体验最好 |
| [腾讯云邮件](https://cloud.tencent.com/product/sem) | 免费试用 | ❌ 不需要 | ✅ | 国内到达率好 |
| [Mailgun](https://mailgun.com) | 前 3 个月每天 100 封 | ⚠️ 完整功能需绑卡 | ⚠️ 国内速度慢 | 全球流行 |
| [Brevo (Sendinblue)](https://brevo.com) | 每天 300 封 | ❌ 不需要 | ⚠️ 国内速度慢 | 欧洲平台，全功能 |
| [EmailJS](https://emailjs.com) | 每月 200 封 | ❌ 不需要 | ✅ | 纯前端发邮件，无需后端 |

---

## OCR & 图像识别

### ⭐ 首选推荐：百度 OCR

| | |
|---|---|
| **网址** | https://ai.baidu.com/tech/ocr |
| **认证** | 🔑 API Key + Secret Key |
| **免费额度** | 慷慨的每日配额（每项服务 1000+ 次/天） |
| **限制** | ⚠️ 需百度账号 + 实名认证；免费层有 QPS 限制 |
| **国内访问** | ✅ 原生 |

国内最好的 OCR 服务。支持身份证、银行卡、营业执照、手写文字、印刷文字。免费额度覆盖大部分个人项目需求。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [腾讯云 OCR](https://cloud.tencent.com/product/ocr) | 每项服务每月 1000 次免费 | ❌ 不需要 | ✅ | 身份证/银行卡识别好 |
| [阿里云 OCR](https://ai.aliyun.com) | 免费试用 | ❌ 不需要 | ✅ | 准确率高 |
| [Mathpix](https://mathpix.com) | 每月 1000 次 | ❌ 不需要 | ⚠️ 国内速度慢 | 数学公式 OCR 最强 |
| [OCR.space](https://ocr.space) | 每月 25000 次 | ❌ 不需要 | ✅ | 简单易用，无中文文档 |
| [Tesseract（自部署）](https://github.com/tesseract-ocr/tesseract) | 无限，免费 | 🌐 N/A | ✅ | 开源，本地运行 |

---

## 支付

### ⭐ 首选推荐：支付宝开放平台

| | |
|---|---|
| **网址** | https://open.alipay.com |
| **认证** | 🔑 AppID + 密钥 |
| **免费额度** | 按笔费率，无月费 |
| **限制** | ⚠️ 需企业或个体工商户资质 |
| **国内访问** | ✅ 原生 |

国内支付的标配。如果你的用户在国内，这是必须集成的。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [微信支付](https://pay.weixin.qq.com) | 按笔费率 | ❌ 不需要 | ✅ | 国内必备 |
| [Stripe](https://stripe.com/docs/api) | 按笔 2.9% + $0.30 | ⚠️ 需美国/欧洲主体 | ⚠️ 可用但慢 | 国际用户首选 |
| [Lemon Squeezy](https://lemonsqueezy.com) | 按笔 5% + $0.50 | ❌ 不需要 | ⚠️ 慢 | 代收税，适合数字商品 |
| [Paddle](https://paddle.com) | 按笔 5% + $0.50 | ❌ 不需要 | ⚠️ 慢 | 代收税 |

---

## 搜索

### ⭐ 首选推荐：SearXNG（自部署）

| | |
|---|---|
| **网址** | https://searxng.org |
| **认证** | 🌐 无（自部署）或取决于实例 |
| **免费额度** | 无限 |
| **限制** | ⚠️ 需自己部署或找公共实例 |
| **国内访问** | ✅ 自部署完美可用 |

元搜索引擎，聚合 Google、Bing、百度、DuckDuckGo 等 70+ 搜索引擎的结果。自部署即可无限免费使用。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [Bing Search API](https://www.microsoft.com/bing/apis) | 每月 1000 次 | ❌ 不需要 | ✅ | 需 Azure 订阅 |
| [SerpAPI](https://serpapi.com) | 每月 100 次搜索 | ❌ 不需要 | ⚠️ 慢 | 通过 API 获取 Google 结果 |
| [Brave Search API](https://brave.com/search/api/) | 每月 2000 次 | ❌ 不需要 | ⚠️ 慢 | 独立索引 |
| [Wikipedia API](https://www.mediawiki.org/wiki/API) | 无限 | 🌐 无需认证 | ✅ | 维基百科，知识查询 |

---

## 金融 & 加密货币

### ⭐ 首选推荐：CoinGecko

| | |
|---|---|
| **网址** | https://www.coingecko.com/api |
| **认证** | 🔑 API Key（有 demo key） |
| **免费额度** | 每分钟 30 次，每月 10000 次 |
| **限制** | ✅ 免费层无明显限制 |
| **国内访问** | ✅ 可用 |

最好的免费加密货币价格 API。不需要银行卡，数据全面。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [AKShare](https://akshare.akfamily.xyz) | 无限，开源 | 🌐 N/A | ✅ | 中国股票、基金、债券数据 |
| [Tushare](https://tushare.pro) | 注册免费 | ❌ 不需要 | ✅ | 中国 A 股数据 |
| [Alpha Vantage](https://alphavantage.co) | 每天 25 次，每月 500 次 | ❌ 不需要 | ✅ | 美股、外汇、加密货币 |
| [Yahoo Finance（非官方）](https://github.com/ranaroussi/yfinance) | 无限 | 🌐 N/A | ✅ | Python 库，无官方 API |
| [Exchange Rate API](https://exchangerate-api.com) | 每月 1500 次 | ❌ 不需要 | ✅ | 简单的汇率转换 |
| [Frankfurter](https://frankfurter.app) | 无限，无需 Key | 🌐 无需认证 | ✅ | 欧央行汇率数据，开源 |

---

## 存储 & CDN

### ⭐ 首选推荐：Cloudflare R2

| | |
|---|---|
| **网址** | https://developers.cloudflare.com/r2/ |
| **认证** | 🔑 API Key |
| **免费额度** | 10GB 存储，每月 1000 万次读，100 万次写 |
| **限制** | ✅ 无流量费用（这点非常重要） |
| **国内访问** | ⚠️ 可用但上传速度不稳定 |

S3 兼容的对象存储，零流量费用。免费层是所有存储厂商中最慷慨的。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [阿里云 OSS](https://aliyun.com/product/oss) | 6 个月内 5GB 免费 | ❌ 不需要 | ✅ | 国内用户最佳 |
| [腾讯云 COS](https://cloud.tencent.com/product/cos) | 6 个月内 50GB 免费 | ❌ 不需要 | ✅ | 国内 CDN 好 |
| [七牛云](https://qiniu.com) | 10GB 永久免费存储 | ❌ 不需要 | ✅ | 国内应用常用 |
| [Supabase Storage](https://supabase.com/storage) | 1GB 免费 | ❌ 不需要 | ✅ | 后端含数据库组合 |
| [AWS S3](https://aws.amazon.com/s3/) | 12 个月内 5GB 免费 | ⚠️ 需要银行卡 | ⚠️ 慢 | 行业标准 |
| [Backblaze B2](https://backblaze.com/b2) | 10GB 永久免费 | ❌ 不需要 | ⚠️ 慢 | S3 兼容 |

---

## 新闻 & 媒体

### ⭐ 首选推荐：天行数据

| | |
|---|---|
| **网址** | https://tianapi.com |
| **认证** | 🔑 API Key |
| **免费额度** | 每天 100 次免费调用 |
| **限制** | ⚠️ 免费层有频率限制 |
| **国内访问** | ✅ 原生 |

中文新闻、笑话、生活百科数据接口，适合中文应用开发。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [NewsAPI](https://newsapi.org) | 每天 100 次，24h 延迟 | ❌ 不需要 | ⚠️ 可能需翻墙 | 英文新闻聚合 |
| [今日头条](https://open.douyin.com) | 免费层 | ❌ 不需要 | ✅ | 字节跳动内容 API |
| [RSS2JSON](https://rss2json.com) | 每天 10000 次 | ❌ 不需要 | ✅ | 将任意 RSS 转为 JSON |
| [GNews](https://gnews.io) | 每天 100 次 | ❌ 不需要 | ⚠️ 慢 | 全球新闻 |

---

## 社交媒体

### ⭐ 首选推荐：微信开放平台

| | |
|---|---|
| **网址** | https://open.weixin.qq.com |
| **认证** | 🔑 AppID + AppSecret |
| **免费额度** | 基础 API 免费使用 |
| **限制** | ⚠️ 需企业认证；个人注册受限 |
| **国内访问** | ✅ 原生 |

中国市场唯一重要的社交 API。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [微博开放平台](https://open.weibo.com) | 免费有频率限制 | ❌ 不需要 | ✅ | 中文社交媒体 |
| [Discord](https://discord.com/developers/docs) | 免费，频率限制宽松 | ❌ 不需要 | ⚠️ 需翻墙 | Bot API，对开发者友好 |
| [Telegram Bot API](https://core.telegram.org/bots/api) | 免费，无限 | 🌐 Bot 无需认证 | ⚠️ 需翻墙 | 全球最佳 Bot 平台 |
| [Reddit API](https://reddit.com/dev/api) | 免费，有频率限制 | ❌ 不需要 | ⚠️ 慢 | 读取 Reddit 数据 |

---

## 政务 & 开放数据

### ⭐ 首选推荐：国家统计局

| | |
|---|---|
| **网址** | https://data.stats.gov.cn |
| **认证** | 🌐 无需认证 |
| **免费额度** | 无限 |
| **限制** | ⚠️ 无正式 API，需要爬虫；数据更新慢 |
| **国内访问** | ✅ 原生 |

中国国家统计数据官方来源。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [Data.gov](https://data.gov) | 无限 | 🌐 无需认证 | ⚠️ 慢 | 美国政府开放数据 |
| [World Bank](https://data.worldbank.org) | 无限 | 🌐 无需认证 | ✅ | 全球经济指标 |
| [UN Data](https://data.un.org) | 无限 | 🌐 无需认证 | ✅ | 联合国人口、经济数据 |
| [天眼查](https://tianyancha.com) | 有限免费 | ❌ 不需要 | ✅ | 中国企业工商信息 |

---

## 开发工具

### ⭐ 首选推荐：GitHub API

| | |
|---|---|
| **网址** | https://docs.github.com/en/rest |
| **认证** | 🔑 OAuth / Personal Access Token |
| **免费额度** | 每小时 5000 次请求（已认证） |
| **限制** | ✅ 频率限制对大多数场景足够 |
| **国内访问** | ✅ 直连 |

对任何开发者工具来说都是最有用的 API。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [Gitee API](https://gitee.com/api) | 免费 | ❌ 不需要 | ✅ | 国内 GitHub 替代 |
| [Docker Hub](https://hub.docker.com) | 匿名 6h 内 100 次拉取，认证后 200 次 | ❌ 不需要 | ⚠️ 慢 | 容器镜像仓库 |
| [npm registry](https://registry.npmjs.org) | 无限 | 🌐 无需认证 | ⚠️ 慢 | 包元数据 |
| [PyPI JSON API](https://pypi.org/pypi) | 无限 | 🌐 无需认证 | ⚠️ 慢 | Python 包信息 |
| [HTTPBin](https://httpbin.org) | 无限 | 🌐 无需认证 | ✅ | HTTP 测试工具 |

---

## 娱乐

### ⭐ 首选推荐：网易云音乐 API（非官方）

| | |
|---|---|
| **网址** | https://github.com/Binaryify/NeteaseCloudMusicApi |
| **认证** | 🔑 基于 Cookie |
| **免费额度** | 无限（自部署） |
| **限制** | ⚠️ 非官方，需自部署；可能随更新失效 |
| **国内访问** | ✅ 原生 |

功能最全的网易云音乐 API。Node.js 自部署。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [QQ 音乐 API（非官方）](https://github.com/jsososo/QQMusicApi) | 无限（自部署） | 🌐 N/A | ✅ | 自部署 |
| [Spotify Web API](https://developer.spotify.com) | 免费 | ❌ 不需要 | ⚠️ 需翻墙 | 丰富的音乐元数据 |
| [The Movie DB](https://themoviedb.org/api) | 无限 | ❌ 不需要 | ✅ | 电影/电视元数据 |
| [OMDB](https://omdbapi.com) | 每天 1000 次 | ❌ 不需要 | ✅ | IMDB 替代 |
| [RAWG](https://rawg.io/apidocs) | 每月 20000 次 | ❌ 不需要 | ✅ | 游戏数据库 |
| [Dicebear Avatars](https://dicebear.com) | 无限 | 🌐 无需认证 | ✅ | 随机头像生成 |

---

## 交通

### ⭐ 首选推荐：高德地图路线规划

| | |
|---|---|
| **网址** | https://lbs.amap.com/api/webservice/guide/api/direction |
| **认证** | 🔑 API Key |
| **免费额度** | 慷慨的每日配额 |
| **限制** | ⚠️ 商业用途需付费 |
| **国内访问** | ✅ 原生 |

国内最好的路线规划 API：驾车、步行、公交、骑行。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [12306（非官方）](https://github.com/Vicosatsa/12306) | 无限（自部署） | 🌐 N/A | ✅ | 火车票查询，爬虫方式 |
| [FlightAware](https://flightaware.com/aeroapi) | 有限免费 | ⚠️ 需要银行卡 | ⚠️ 慢 | 航班追踪 |
| [OpenSky Network](https://opensky-network.org/api) | 每天 400 次 | ❌ 不需要 | ✅ | 实时航班数据 |
| [TransitLand](https://transit.land) | 无限 | 🌐 无需认证 | ⚠️ 慢 | 全球公交数据 |

---

## 健康 & 科学

### ⭐ 首选推荐：Open FDA

| | |
|---|---|
| **网址** | https://open.fda.gov |
| **认证** | 🔑 API Key（可选，有 Key 频率更高） |
| **免费额度** | 无 Key 每分钟 240 次，有 Key 每天 120000 次 |
| **限制** | ⚠️ 数据以美国为主 |
| **国内访问** | ✅ 可用 |

FDA 药品、医疗器械、食品数据。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [COVID-19 Data](https://github.com/CSSEGISandData/COVID-19) | 无限 | 🌐 无需认证 | ✅ | 约翰霍普金斯大学数据集 |
| [PubChem](https://pubchem.ncbi.nlm.nih.gov) | 无限 | 🌐 无需认证 | ✅ | 化学数据库 |
| [NCBI](https://www.ncbi.nlm.nih.gov/books/NBK25501/) | 无限 | ❌ 不需要 | ✅ | 生物技术/生命科学 |
| [NASA API](https://api.nasa.gov) | 每小时 1000 次 | ❌ 不需要 | ✅ | 太空、火星车、每日天文图 |
| [OpenWeather Air Pollution](https://openweathermap.org/api/air-pollution) | 包含在免费层中 | ❌ 不需要 | ⚠️ 慢 | 空气质量数据 |

---

## 身份认证

### ⭐ 首选推荐：Supabase Auth

| | |
|---|---|
| **网址** | https://supabase.com/auth |
| **认证** | 🔑 API Key |
| **免费额度** | 50000 月活用户免费 |
| **限制** | ✅ 对初创项目非常慷慨 |
| **国内访问** | ✅ 可用 |

开源全功能认证：社交登录、MFA、SSO、无密码。含数据库和存储。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [Auth0 (Okta)](https://auth0.com) | 7000 月活用户免费 | ❌ 不需要 | ⚠️ 可能慢 | 功能最全 |
| [Clerk](https://clerk.com) | 10000 月活免费 | ❌ 不需要 | ⚠️ 慢 | React 应用的最佳 DX |
| [Firebase Auth](https://firebase.google.com/products/auth) | 无限（电话认证除外） | ❌ 不需要 | ⚠️ 控制台需翻墙 | Google，手机/匿名认证 |
| [Logto](https://logto.io) | 5000 月活免费 | ❌ 不需要 | ✅ | 开源，可自部署 |
| [Casdoor](https://casdoor.com) | 无限（自部署） | 🌐 N/A | ✅ | 中国开源认证方案 |

---

## 效率工具

### ⭐ 首选推荐：飞书开放平台

| | |
|---|---|
| **网址** | https://open.feishu.cn |
| **认证** | 🔑 App ID + App Secret |
| **免费额度** | 工作区内免费使用 |
| **限制** | ✅ 个人版功能丰富 |
| **国内访问** | ✅ 原生 |

读写飞书文档、多维表格、日历、消息。国内企业开发的最佳搭档。

### 替代方案

| API | 免费额度 | 需要银行卡？ | 国内可用？ | 备注 |
|-----|---------|------------|-----------|------|
| [钉钉开放平台](https://open.dingtalk.com) | 工作区内免费 | ❌ 不需要 | ✅ | 中国企业办公 |
| [Notion API](https://developers.notion.com) | 免费账户完整 API | ❌ 不需要 | ⚠️ Webhook 可能慢 | 读写 Notion 页面和数据库 |
| [Todoist API](https://developer.todoist.com) | 免费 | ❌ 不需要 | ✅ | 任务管理 |
| [Trello API](https://developer.atlassian.com/cloud/trello/) | 无限 | ❌ 不需要 | ⚠️ 慢 | 看板工具 |
| [Cal.com API](https://cal.com/docs/api) | 自部署无限 | 🌐 N/A | ✅ | 开源日程安排 |

---

## 贡献指南

欢迎贡献！提交 PR 前请阅读 [CONTRIBUTING.md](./CONTRIBUTING.md)。

### 基本规则

- 每个 API 必须有真正的免费额度（不只是试用）
- 必须国内可访问（如有翻墙需求请注明）
- 必须包含真实限制说明
- 一次 PR 只添加一个 API

## 许可证

[MIT](./LICENSE)

## Star History

⭐ 如果这个列表对你有帮助，请点个 Star，帮助更多开发者发现它。
