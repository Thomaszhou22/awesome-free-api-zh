# 🌐 Awesome Free API

> A curated list of free APIs that actually work in China — no VPN, no US credit card, no hidden traps.
>
> 每个分类精选最佳 API，标注限制条件，提供替代方案。

[**🇨🇳 中文版**](./README_zh.md) | **🇺🇸 English**

---

## Why This List?

[public-apis](https://github.com/public-apis/public-apis) has 448k stars and 1400+ APIs. But most of them:

- Require a US/EU credit card to sign up
- Are blocked or slow behind the GFW
- Have no Chinese documentation
- Got deprecated years ago and nobody noticed

This list fixes that. Every API here is:

1. **Accessible from mainland China** without VPN
2. **Has a genuine free tier** (not just a 7-day trial)
3. **Tested and current** as of 2026
4. **Annotated with real limitations** — region locks, card requirements, rate limits

## How to Read This List

| Symbol | Meaning |
|--------|---------|
| ⭐ | Top pick for this category |
| ✅ | No credit card, no VPN, works out of the box |
| ⚠️ | Has limitations (region, rate, card) — read the note |
| ❌ | Free tier exists but major caveats |
| 🔑 | Requires API key |
| 🌐 | No auth needed |

For each category, you get:
- **Best Pick** — the one to try first
- **Limitations** — what they don't tell you on the landing page
- **Alternatives** — ranked by usability

---

## Table of Contents

- [AI & LLM](#ai--llm)
- [Weather](#weather)
- [Maps & Geolocation](#maps--geolocation)
- [Translation](#translation)
- [SMS & Verification](#sms--verification)
- [Email](#email)
- [OCR & Image Recognition](#ocr--image-recognition)
- [Payment](#payment)
- [Search](#search)
- [Finance & Crypto](#finance--crypto)
- [Storage & CDN](#storage--cdn)
- [News & Media](#news--media)
- [Social Media](#social-media)
- [Government & Open Data](#government--open-data)
- [Dev Tools](#dev-tools)
- [Entertainment](#entertainment)
- [Transport](#transport)
- [Health & Science](#health--science)
- [Authentication](#authentication)
- [Productivity](#productivity)

---

## AI & LLM

### ⭐ Best Pick: SiliconFlow (硅基流动)

| | |
|---|---|
| **URL** | https://siliconflow.cn |
| **Auth** | 🔑 API Key (phone registration) |
| **Free Tier** | ¥14 signup credit + many free open-source models |
| **Models** | Qwen, DeepSeek, GLM, Llama, Mistral, etc. |
| **Limitations** | ⚠️ Rate limited on free tier;实名认证 required for some models |
| **OpenAI Compatible** | ✅ Yes |
| **China Access** | ✅ Direct, no VPN |

The best starting point for Chinese developers. OpenAI-compatible endpoint, dozens of free models, and phone-number signup with no credit card.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [Zhipu AI (智谱)](https://open.bigmodel.cn) | GLM-4-Flash free forever, 5M tokens signup bonus | ❌ No card | ✅ | GLM models, OpenAI-compatible |
| [Google AI Studio (Gemini)](https://aistudio.google.com) | Gemini Flash: 1500 req/day, Pro: 25 req/day | ❌ No card | ⚠️ Needs VPN for signup, API works after | 1M token context on Flash |
| [Groq](https://groq.com) | 30 req/min, very fast (~500 tok/s) | ❌ No card | ⚠️ API works but site needs VPN | Llama, Mixtral, Gemma |
| [Cloudflare Workers AI](https://developers.cloudflare.com/workers-ai/) | 10,000 requests/day forever | ❌ No card | ✅ | Llama, Mistral, Stable Diffusion |
| [DeepSeek](https://platform.deepseek.com) | Limited free trial credits | ❌ No card | ✅ | DeepSeek-V3, coding focused |
| [Qwen (Bailian/百炼)](https://bailian.console.aliyun.com) | 70M tokens signup bonus | ❌ No card | ✅ | Qwen series, Alibaba |
| [Moonshot (Kimi)](https://platform.moonshot.cn) | Free tier with rate limits | ❌ No card | ✅ | Long context (200K) |
| [Baidu ERNIE (千帆)](https://qianfan.baidubce.com) | ERNIE Speed & Lite free | ❌ No card | ✅ | Real-name verification |
| [iFlytek (讯飞星火)](https://xinghuo.xfyun.cn) | Spark Lite free forever | ❌ No card | ✅ | Real-name verification |
| [Tencent Hunyuan](https://cloud.tencent.com/product/hunyuan) | 1M tokens free for 1 year | ❌ No card | ✅ | Tencent Cloud account |
| [OpenRouter](https://openrouter.ai) | Free models (:free suffix), 50 req/day | ❌ No card | ⚠️ Site needs VPN | 300+ models, one API key |
| [Mistral](https://console.mistral.ai) | Mistral Small + Codestral free tier | ❌ No card | ⚠️ Needs VPN | European, OpenAI-compatible |
| [Cerebras](https://cerebras.ai) | 1M tokens/day free | ❌ No card | ⚠️ Needs VPN | Fastest inference (gpt-oss-120b) |
| [Coze (扣子)](https://www.coze.cn) | Free tier with generous limits | ❌ No card | ✅ | ByteDance, bot builder + API |

---

## Weather

### ⭐ Best Pick: Open-Meteo

| | |
|---|---|
| **URL** | https://open-meteo.com |
| **Auth** | 🌐 No auth needed |
| **Free Tier** | 10,000 requests/day, truly free forever |
| **Limitations** | ✅ None for non-commercial use |
| **China Access** | ✅ Direct |

No API key, no signup, just call the URL. Global coverage including all Chinese cities. Commercial use requires a paid license.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [和风天气 (QWeather)](https://dev.qweather.com) | 1,000 calls/day free | ❌ No card | ✅ | Best for Chinese cities, Chinese docs |
| [中央气象台](http://www.nmc.cn) | Free, unofficial | 🌐 No auth | ✅ | Official but no API docs |
| [wttr.in](https://wttr.in) | Unlimited, no auth | 🌐 None | ✅ | Text-based weather, great for CLI |
| [Weatherstack](https://weatherstack.com) | 250 req/month | ⚠️ Card for free tier | ✅ | Slower on free tier |
| [OpenWeatherMap](https://openweathermap.org) | 60 calls/min, 1M/month | ❌ No card | ⚠️ Slow from China | Most popular globally |

---

## Maps & Geolocation

### ⭐ Best Pick: Amap (高德地图)

| | |
|---|---|
| **URL** | https://lbs.amap.com |
| **Auth** | 🔑 API Key |
| **Free Tier** | Very generous for personal use |
| **Limitations** | ⚠️ Commercial use needs paid plan; daily quotas vary by service |
| **China Access** | ✅ Native |

Best mapping API for China. Detailed POI data, routing, geocoding, static maps. Chinese documentation is excellent.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [Baidu Maps (百度地图)](https://lbsyun.baidu.com) | Generous free tier | ❌ No card | ✅ | Great for Chinese addressing |
| [Tencent Maps (腾讯地图)](https://lbs.qq.com) | Free for personal | ❌ No card | ✅ | Good for WeChat mini-programs |
| [IP-API](https://ip-api.com) | 45 req/min, no key | 🌐 No auth | ✅ | IP geolocation, no signup |
| [IPinfo](https://ipinfo.io) | 50,000 req/month | ❌ No card | ✅ | Clean IP data |
| [Nominatim (OpenStreetMap)](https://nominatim.openstreetmap.org) | 1 req/sec, no key | 🌐 No auth | ✅ | Global, community-driven |

---

## Translation

### ⭐ Best Pick: DeepL Free

| | |
|---|---|
| **URL** | https://deepl.com/pro-api |
| **Auth** | 🔑 API Key |
| **Free Tier** | 500,000 chars/month |
| **Limitations** | ⚠️ Requires registration; API endpoint may need proxy from China |
| **China Access** | ⚠️ API works but signup page may need VPN |

Best translation quality, especially for EN<->ZH. The free tier is generous.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [百度翻译 (Baidu Translate)](https://fanyi-api.baidu.com) | Standard: free unlimited; QPS: 1-10 | ❌ No card | ✅ | Best Chinese translation API |
| [有道翻译 (Youdao)](https://ai.youdao.com) | Free trial quota | ❌ No card | ✅ | Good for EN<->ZH |
| [腾讯翻译君](https://cloud.tencent.com/product/tmt) | 5M chars/month free | ❌ No card | ✅ | Tencent, integrates with WeChat |
| [Google Translate](https://cloud.google.com/translate) | 500,000 chars/month | ❌ No card | ❌ Needs VPN | Best quality but blocked |
| [MyMemory](https://mymemory.translated.net/api/) | 5,000 chars/day, 50K/email | 🌐 No auth | ✅ | No signup, simple |
| [LibreTranslate](https://libretranslate.com) | Free tier available | ❌ No card | ✅ | Open source, self-hostable |

---

## SMS & Verification

### ⭐ Best Pick: Chinese SMS Aggregators

| | |
|---|---|
| **URL** | Various (see alternatives) |
| **Auth** | 🔑 API Key |
| **Free Tier** | Usually 100-200 free SMS on signup |
| **Limitations** | ⚠️ Real-name verification required; content template approval needed |
| **China Access** | ✅ Native |

No single winner here — Chinese SMS APIs are commodity services. Pick based on your cloud provider.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [阿里云短信](https://dy.aliyun.com) | 100 free SMS (new users) | ❌ No card | ✅ | Enterprise real-name needed |
| [腾讯云短信](https://cloud.tencent.com/product/sms) | 100 free SMS (new users) | ❌ No card | ✅ | Best for WeChat ecosystem |
| [华为云短信](https://www.huaweicloud.com/product/msgsms.html) | Free trial | ❌ No card | ✅ | Good delivery rate |
| [Twilio](https://twilio.com) | Trial credit $15 | ⚠️ US card for full | ⚠️ Works but slow from China | Global gold standard |
| [MessageBird](https://messagebird.com) | Free trial | ⚠️ Card for full | ⚠️ Slow from China | EU alternative to Twilio |

---

## Email

### ⭐ Best Pick: Resend

| | |
|---|---|
| **URL** | https://resend.com |
| **Auth** | 🔑 API Key |
| **Free Tier** | 3,000 emails/month, 100 emails/day |
| **Limitations** | ⚠️ Domain verification required; signup may need VPN |
| **China Access** | ⚠️ API works, dashboard may be slow |

Cleanest developer experience for transactional email. React Email integration.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [阿里云邮件推送](https://dm.console.aliyun.com) | 200 free/day for new users | ❌ No card | ✅ | Best for Chinese domains |
| [腾讯云邮件](https://cloud.tencent.com/product/sem) | Free trial | ❌ No card | ✅ | Good deliverability in China |
| [Mailgun](https://mailgun.com) | 100 emails/day, first 3 months | ⚠️ Card for full | ⚠️ Slow from China | Popular globally |
| [Brevo (Sendinblue)](https://brevo.com) | 300 emails/day | ❌ No card | ⚠️ Slow | EU-based, all-in-one |
| [EmailJS](https://emailjs.com) | 200 emails/month | ❌ No card | ✅ | Client-side email, no backend |

---

## OCR & Image Recognition

### ⭐ Best Pick: Baidu OCR

| | |
|---|---|
| **URL** | https://ai.baidu.com/tech/ocr |
| **Auth** | 🔑 API Key + Secret Key |
| **Free Tier** | Generous daily quotas (1,000+ calls/day per service) |
| **Limitations** | ⚠️ Baidu account + real-name needed; QPS limits on free tier |
| **China Access** | ✅ Native |

Best Chinese OCR. Handles ID cards, bank cards, licenses, handwriting, printed text. The free tier covers most personal projects.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [腾讯云 OCR](https://cloud.tencent.com/product/ocr) | 1,000 calls/month free per service | ❌ No card | ✅ | Good for ID/bank card OCR |
| [阿里云 OCR](https://ai.aliyun.com) | Free trial | ❌ No card | ✅ | High accuracy |
| [Mathpix](https://mathpix.com) | 1,000 SNIP/month | ❌ No card | ⚠️ Slow | Best for math formula OCR |
| [OCR.space](https://ocr.space) | 25,000 calls/month | ❌ No card | ✅ | Simple, no Chinese docs |
| [Tesseract (self-host)](https://github.com/tesseract-ocr/tesseract) | Unlimited, free | 🌐 N/A | ✅ | Open source, local |

---

## Payment

### ⭐ Best Pick: Stripe

| | |
|---|---|
| **URL** | https://stripe.com/docs/api |
| **Auth** | 🔑 API Key |
| **Free Tier** | No monthly fee, 2.9% + 30¢ per transaction |
| **Limitations** | ❌ Requires US/EU/UK business entity for full features; China entities limited |
| **China Access** | ⚠️ API works but dashboard may be slow |

Best developer experience for payment APIs. If you're building for international users, this is the one.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [支付宝开放平台](https://open.alipay.com) | Per-transaction fee, no monthly | ❌ No card | ✅ | Must for Chinese payments |
| [微信支付](https://pay.weixin.qq.com) | Per-transaction fee | ❌ No card | ✅ | Must for Chinese payments |
| [Lemon Squeezy](https://lemonsqueezy.com) | 5% + 50¢ per transaction | ❌ No card | ⚠️ Slow | Merchant of record (handles tax) |
| [Paddle](https://paddle.com) | 5% + 50¢ per transaction | ❌ No card | ⚠️ Slow | Merchant of record |

---

## Search

### ⭐ Best Pick: SearXNG (self-hosted)

| | |
|---|---|
| **URL** | https://searxng.org |
| **Auth** | 🌐 None (self-hosted) or instance-dependent |
| **Free Tier** | Unlimited |
| **Limitations** | ⚠️ Need to self-host or find a public instance |
| **China Access** | ✅ Self-hosted works perfectly |

Meta-search engine that aggregates results from Google, Bing, Baidu, DuckDuckGo, and 70+ others. Host it yourself for unlimited, free, uncensored search.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [Bing Search API](https://www.microsoft.com/bing/apis) | 1,000 calls/month | ❌ No card | ✅ | Azure subscription needed |
| [SerpAPI](https://serpapi.com) | 100 searches/month | ❌ No card | ⚠️ Slow | Google results via API |
| [Brave Search API](https://brave.com/search/api/) | 2,000 queries/month | ❌ No card | ⚠️ Slow | Independent index |
| [Wikipedia API](https://www.mediawiki.org/wiki/API) | Unlimited | 🌐 No auth | ✅ | Wikimedia, great for knowledge |

---

## Finance & Crypto

### ⭐ Best Pick: CoinGecko

| | |
|---|---|
| **URL** | https://www.coingecko.com/api |
| **Auth** | 🔑 API Key (demo key available) |
| **Free Tier** | 30 calls/min, 10,000 calls/month |
| **Limitations** | ✅ None for the free tier |
| **China Access** | ✅ Works |

Best free crypto price API. No credit card, comprehensive data.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [AKShare](https://akshare.akfamily.xyz) | Unlimited, open source | 🌐 N/A | ✅ | Chinese stocks, funds, bonds |
| [Tushare](https://tushare.pro) | Free with registration | ❌ No card | ✅ | Chinese A-share data |
| [Alpha Vantage](https://alphavantage.co) | 25 req/day, 500/month | ❌ No card | ✅ | US stocks, forex, crypto |
| [Yahoo Finance (unofficial)](https://github.com/ranaroussi/yfinance) | Unlimited | 🌐 N/A | ✅ | Python lib, no official API |
| [Exchange Rate API](https://exchangerate-api.com) | 1,500 req/month | ❌ No card | ✅ | Simple currency conversion |
| [Frankfurter](https://frankfurter.app) | Unlimited, no key | 🌐 No auth | ✅ | ECB rates, open source |

---

## Storage & CDN

### ⭐ Best Pick: Cloudflare R2

| | |
|---|---|
| **URL** | https://developers.cloudflare.com/r2/ |
| **Auth** | 🔑 API Key |
| **Free Tier** | 10GB storage, 10M read ops/month, 1M write ops/month |
| **Limitations** | ✅ No egress fees (this is huge) |
| **China Access** | ⚠️ Works but upload speed varies |

S3-compatible object storage with zero egress fees. The free tier is the most generous of any storage provider.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [阿里云 OSS](https://aliyun.com/product/oss) | 5GB free for 6 months | ❌ No card | ✅ | Best for Chinese users |
| [腾讯云 COS](https://cloud.tencent.com/product/cos) | 50GB free for 6 months | ❌ No card | ✅ | Good CDN in China |
| [七牛云](https://qiniu.com) | 10GB free storage forever | ❌ No card | ✅ | Popular for Chinese apps |
| [Supabase Storage](https://supabase.com/storage) | 1GB free | ❌ No card | ✅ | Backend combo with DB |
| [AWS S3](https://aws.amazon.com/s3/) | 5GB free for 12 months | ⚠️ Card required | ⚠️ Slow | Industry standard |
| [Backblaze B2](https://backblaze.com/b2) | 10GB free forever | ❌ No card | ⚠️ Slow | S3 compatible |

---

## News & Media

### ⭐ Best Pick: NewsAPI

| | |
|---|---|
| **URL** | https://newsapi.org |
| **Auth** | 🔑 API Key |
| **Free Tier** | 100 requests/day, articles 24h delayed |
| **Limitations** | ⚠️ No publishing on free tier; 24h delay |
| **China Access** | ⚠️ May need VPN |

Best for English news aggregation.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [天行数据](https://tianapi.com) | 100 calls/day free | ❌ No card | ✅ | Chinese news, jokes, facts |
| [今日头条推荐](https://open.douyin.com) | Free tier | ❌ No card | ✅ | ByteDance content API |
| [RSS2JSON](https://rss2json.com) | 10,000 API calls/day | ❌ No card | ✅ | Convert any RSS to JSON |
| [GNews](https://gnews.io) | 100 requests/day | ❌ No card | ⚠️ Slow | Global news |

---

## Social Media

### ⭐ Best Pick: WeChat Open Platform

| | |
|---|---|
| **URL** | https://open.weixin.qq.com |
| **Auth** | 🔑 AppID + AppSecret |
| **Free Tier** | Free for basic API access |
| **Limitations** | ⚠️ Requires verified organization; individual registration limited |
| **China Access** | ✅ Native |

The only social API that matters for the Chinese market.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [微博开放平台](https://open.weibo.com) | Free with rate limits | ❌ No card | ✅ | Chinese Twitter alternative |
| [Discord](https://discord.com/developers/docs) | Free, generous rate limits | ❌ No card | ⚠️ Needs VPN | Bot API, very developer-friendly |
| [Telegram Bot API](https://core.telegram.org/bots/api) | Free, unlimited | 🌐 No auth needed for bots | ⚠️ Needs VPN | Best bot platform globally |
| [Reddit API](https://reddit.com/dev/api) | Free, rate limited | ❌ No card | ⚠️ Slow | Read Reddit data |

---

## Government & Open Data

### ⭐ Best Pick: 国家统计局

| | |
|---|---|
| **URL** | https://data.stats.gov.cn |
| **Auth** | 🌐 No auth |
| **Free Tier** | Unlimited |
| **Limitations** | ⚠️ No formal API; needs web scraping; data updates slowly |
| **China Access** | ✅ Native |

Official Chinese government statistics.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [Data.gov](https://data.gov) | Unlimited | 🌐 No auth | ⚠️ Slow | US government open data |
| [World Bank](https://data.worldbank.org) | Unlimited | 🌐 No auth | ✅ | Global economic indicators |
| [UN Data](https://data.un.org) | Unlimited | 🌐 No auth | ✅ | Demographics, economy |
| [天眼查](https://tianyancha.com) | Limited free | ❌ No card | ✅ | Chinese business registry |

---

## Dev Tools

### ⭐ Best Pick: GitHub API

| | |
|---|---|
| **URL** | https://docs.github.com/en/rest |
| **Auth** | 🔑 OAuth / Personal Access Token |
| **Free Tier** | 5,000 requests/hour (authenticated) |
| **Limitations** | ✅ Rate limit is generous for most use cases |
| **China Access** | ✅ Direct |

The most useful API for any developer tool.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [Gitee API](https://gitee.com/api) | Free | ❌ No card | ✅ | Chinese GitHub alternative |
| [Docker Hub](https://hub.docker.com) | 100 pulls/6h (anonymous), 200 (auth) | ❌ No card | ⚠️ Slow | Container registry |
| [npm registry](https://registry.npmjs.org) | Unlimited | 🌐 No auth | ⚠️ Slow | Package metadata |
| [PyPI JSON API](https://pypi.org/pypi) | Unlimited | 🌐 No auth | ⚠️ Slow | Python package info |
| [Postman API Network](https://postman.com/api-network) | Free | ❌ No card | ✅ | API collection |
| [HTTPBin](https://httpbin.org) | Unlimited | 🌐 No auth | ✅ | HTTP testing |

---

## Entertainment

### ⭐ Best Pick: NetEase Cloud Music API (unofficial)

| | |
|---|---|
| **URL** | https://github.com/Binaryify/NeteaseCloudMusicApi |
| **Auth** | 🔑 Cookie-based |
| **Free Tier** | Unlimited (self-hosted) |
| **Limitations** | ⚠️ Unofficial; self-host required; may break with updates |
| **China Access** | ✅ Native |

The most feature-complete NetEase Cloud Music API. Self-host with Node.js.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [QQ Music API (unofficial)](https://github.com/jsososo/QQMusicApi) | Unlimited (self-hosted) | 🌐 N/A | ✅ | Self-hosted |
| [Spotify Web API](https://developer.spotify.com) | Free | ❌ No card | ⚠️ Needs VPN | Rich music metadata |
| [The Movie DB](https://themoviedb.org/api) | Unlimited | ❌ No card | ✅ | Movie/TV metadata |
| [OMDB](https://omdbapi.com) | 1,000 req/day | ❌ No card | ✅ | IMDB alternative |
| [RAWG](https://rawg.io/apidocs) | 20,000 req/month | ❌ No card | ✅ | Video game database |
| [JokeAPI](https://v2.jokeapi.dev) | Unlimited | 🌐 No auth | ✅ | Programming jokes |
| [Dicebear Avatars](https://dicebear.com) | Unlimited | 🌐 No auth | ✅ | Generate random avatars |

---

## Transport

### ⭐ Best Pick: 高德地图路线规划

| | |
|---|---|
| **URL** | https://lbs.amap.com/api/webservice/guide/api/direction |
| **Auth** | 🔑 API Key |
| **Free Tier** | Generous daily quotas |
| **Limitations** | ⚠️ Commercial use requires paid plan |
| **China Access** | ✅ Native |

Best routing API for China: driving, walking, transit, cycling.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [12306 (unofficial)](https://github.com/Vicosatsa/12306) | Unlimited (self-hosted) | 🌐 N/A | ✅ | Train tickets, scrape-based |
| [FlightAware](https://flightaware.com/aeroapi) | Limited free | ⚠️ Card needed | ⚠️ Slow | Flight tracking |
| [OpenSky Network](https://opensky-network.org/api) | 400 calls/day | ❌ No card | ✅ | Live flight data |
| [TransitLand](https://transit.land) | Unlimited | 🌐 No auth | ⚠️ Slow | Global transit data |

---

## Health & Science

### ⭐ Best Pick: Open FDA

| | |
|---|---|
| **URL** | https://open.fda.gov |
| **Auth** | 🔑 API Key (optional, higher limits) |
| **Free Tier** | 240 req/min without key, 120,000/day with key |
| **Limitations** | ⚠️ US-centric data |
| **China Access** | ✅ Works |

FDA drug, device, and food data.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [COVID-19 Data](https://github.com/CSSEGISandData/COVID-19) | Unlimited | 🌐 No auth | ✅ | JHU dataset |
| [PubChem](https://pubchem.ncbi.nlm.nih.gov) | Unlimited | 🌐 No auth | ✅ | Chemistry database |
| [NCBI](https://www.ncbi.nlm.nih.gov/books/NBK25501/) | Unlimited | ❌ No card | ✅ | Biotech/life sciences |
| [NASA API](https://api.nasa.gov) | 1,000 req/hour | ❌ No card | ✅ | Space, Mars rover, APOD |
| [OpenWeather Air Pollution](https://openweathermap.org/api/air-pollution) | Included in free tier | ❌ No card | ⚠️ Slow | Air quality data |

---

## Authentication

### ⭐ Best Pick: Auth0 (by Okta)

| | |
|---|---|
| **URL** | https://auth0.com |
| **Auth** | 🔑 API Key |
| **Free Tier** | 7,000 active users, unlimited logins |
| **Limitations** | ✅ Very generous for startups |
| **China Access** | ⚠️ Works but may be slow |

Full-featured auth: social login, MFA, SSO, passwordless.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [Supabase Auth](https://supabase.com/auth) | 50,000 MAU free | ❌ No card | ✅ | Open source, includes DB |
| [Clerk](https://clerk.com) | 10,000 MAU free | ❌ No card | ⚠️ Slow | Best DX for React apps |
| [Firebase Auth](https://firebase.google.com/products/auth) | Unlimited (except phone auth) | ❌ No card | ⚠️ Needs VPN for console | Google, phone anonymous |
| [Logto](https://logto.io) | 5,000 MAU free | ❌ No card | ✅ | Open source, self-hostable |
| [Casdoor](https://casdoor.com) | Unlimited (self-hosted) | 🌐 N/A | ✅ | Chinese open-source auth |

---

## Productivity

### ⭐ Best Pick: Notion API

| | |
|---|---|
| **URL** | https://developers.notion.com |
| **Auth** | 🔑 OAuth / Internal Integration Token |
| **Free Tier** | Full API access for free accounts |
| **Limitations** | ✅ None for personal use |
| **China Access** | ⚠️ Webhook may be slow; API works |

Read and write Notion pages, databases, and blocks programmatically.

### Alternatives

| API | Free Tier | Card? | China? | Notes |
|-----|-----------|-------|--------|-------|
| [Feishu Open API (飞书)](https://open.feishu.cn) | Free with workspace | ❌ No card | ✅ | Chinese enterprise, very capable |
| [DingTalk API (钉钉)](https://open.dingtalk.com) | Free with workspace | ❌ No card | ✅ | Chinese enterprise |
| [Todoist API](https://developer.todoist.com) | Free with Todoist account | ❌ No card | ✅ | Task management |
| [Trello API](https://developer.atlassian.com/cloud/trello/) | Unlimited | ❌ No card | ⚠️ Slow | Kanban boards |
| [Cal.com API](https://cal.com/docs/api) | Self-hosted unlimited | 🌐 N/A | ✅ | Open-source scheduling |

---

## Contributing

Contributions are welcome! Please read the [CONTRIBUTING.md](./CONTRIBUTING.md) before submitting a PR.

### Guidelines

- Every API must have a genuine free tier (not just a trial)
- Must be accessible from mainland China (note if VPN needed)
- Include real limitations — don't hide the catch
- One PR per API addition

## License

[MIT](./LICENSE)

## Star History

⭐ If this list helped you, please give it a star — it helps other developers discover it.
