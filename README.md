# AI модельдерінің бағасын салыстыру және ресми жазылымдарды қарау құралы (Қазақстан, 2026)

[![Live Data](https://img.shields.io/badge/Тірі%20тарифтер-әр%206%20сағат%20сайын-2563eb)](https://rullm.org/kk/prices/)
[![Official Subscriptions](https://img.shields.io/badge/Ресми%20жазылымдар-50%20ел%20₽%20%2F%20₸-16a34a)](https://rullm.org/kk/subscriptions/)
[![Gateways](https://img.shields.io/badge/AI%20API%20шлюздері-17%20провайдер-f59e0b)](https://rullm.org/kk/)
[![License: MIT](https://img.shields.io/badge/License-MIT-slate.svg)](LICENSE)

Қазақстан және ТМД әзірлеушілері мен пайдаланушыларына арналған **AI модельдерінің API бағаларын салыстыру** және **ChatGPT, Claude, Google AI Gemini, SuperGrok ресми жазылымдарын 50 ел бойынша қарауға арналған** ашық дерекқор (JSON / CSV) мен Node.js / Python CLI құралы.

> **Әр 6 сағат сайын автоматты жаңаратын интерактивті веб-нұсқа:**
> - **AI API токендері мен жазылымдар калькуляторы (₸ / ₽):** [rullm.org/kk/calculator/](https://rullm.org/kk/calculator/?utm_source=github&utm_medium=prices-kz)
> - **Ресми AI жазылымдар матрицасы (50 ел, 18 тариф):** [rullm.org/kk/subscriptions/](https://rullm.org/kk/subscriptions/?utm_source=github&utm_medium=prices-kz)
> - **17 AI API шлюзін бір модель бойынша салыстыру және TTFT жылдамдығы:** [rullm.org/kk/prices/](https://rullm.org/kk/prices/?utm_source=github&utm_medium=prices-kz)
> - **Қазақстанға арналған толық рейтинг (Kaspi / USDT / Binance Pay):** [rullm.org/kk/](https://rullm.org/kk/?utm_source=github&utm_medium=prices-kz)
> - **Орыс тіліндегі нұсқа (Русский / РФ):** [`kasaraexp/ai-sravnenie-cen-modelej-i-podpisok-ru`](https://github.com/kasaraexp/ai-sravnenie-cen-modelej-i-podpisok-ru)

---

## Бұл репозиторийдің мүмкіндіктері

1. **Ресми AI жазылымдардың бағасын қарау** — **ChatGPT Plus, ChatGPT Go, ChatGPT Pro 100/200/500, Google AI Plus/Pro/Ultra (Gemini), Claude Pro/Max/Ultra және SuperGrok** тарифтерін 50 елдегі App Store бағаларымен рубль (₽) және шамамен теңге (₸, `1 ₽ ≈ 6 ₸`) баламасында салыстыру.
2. **17 AI API шлюзінің тәуелсіз рейтингі** — 1 миллион токен бағасы, алғашқы токен жылдамдығы (**TTFT**), 3 күндік аптайм, **Қазақстаннан төлем жасау (USDT, Binance Pay, халықаралық карталар)**, **Prompt Caching** арқылы 90% дейін үнемдеу және **Claude Code / Codex CLI / Cursor** нативті қолдауы.
3. **Тәуелсіздіксіз дайын CLI құралдары** (`cli.mjs` және `ai_price_viewer.py`) — [`rullm.org/radar-status.json`](https://rullm.org/radar-status.json) адресінен тікелей тірі тарифтерді жүктейді (интернет болмаса локалды дерекқорды қолданады).
4. **Ашық деректер жиынтығы (Excel, Google Sheets, Python)** — [`data/official-subscriptions-summary.csv`](data/official-subscriptions-summary.csv), [`data/official-subscriptions-rub.json`](data/official-subscriptions-rub.json), [`data/ai-gateways-17.csv`](data/ai-gateways-17.csv), [`data/ai-gateways-17.json`](data/ai-gateways-17.json).

---

## 1. Ресми AI жазылымдар бағасы (2026-12-07, 1 USD = 83.1739 ₽, ~1 ₽ ≈ 6 ₸)

**ChatGPT Plus / Pro**, **Claude Pro / Max**, **Google AI Gemini** және **SuperGrok** ресми жазылымдары әлемнің әртүрлі елдерінде қанша тұрады:

| Сервис | Тариф | Әлемдегі ең арзан баға (₽ / ~₸) | Түркия (₽) | АҚШ (₽) | АҚШ-қа қарағанда үнем |
|---|---|---:|---:|---:|---:|
| **ChatGPT** (OpenAI) | ChatGPT Plus (1 ай) | **1 301 ₽** (~7 806 ₸, Филиппин) | 1 634 ₽ | 1 663 ₽ | **−22%** |
| **ChatGPT** (OpenAI) | ChatGPT Go (1 ай) | **340 ₽** (~2 040 ₸, Индонезия) | 409 ₽ | 665 ₽ | **−49%** |
| **ChatGPT** (OpenAI) | ChatGPT Pro 100 (1 ай) | **7 673 ₽** (~46 038 ₸, Бразилия) | 8 661 ₽ | 8 317 ₽ | **−8%** |
| **ChatGPT** (OpenAI) | ChatGPT Pro 200 (1 ай) | **13 006 ₽** (~78 036 ₸, Филиппин) | 16 342 ₽ | 16 635 ₽ | **−22%** |
| **ChatGPT** (OpenAI) | ChatGPT Pro 500 (1 ай) | **38 006 ₽** (~228 036 ₸, Бразилия) | 43 305 ₽ | 41 587 ₽ | **−9%** |
| **Gemini** (Google) | Google AI Pro (5 TB) (1 ай) | **1 417 ₽** (~8 502 ₸, Бразилия) | 1 634 ₽ | 1 663 ₽ | **−15%** |
| **Gemini** (Google) | Google AI Plus (400 GB) (1 ай) | **365 ₽** (~2 190 ₸, Бразилия) | 409 ₽ | 415 ₽ | **−12%** |
| **Gemini** (Google) | Google AI Plus (2 TB) (1 ай) | **726 ₽** (~4 356 ₸, Чили) | 817 ₽ | — | — |
| **Gemini** (Google) | Google AI Plus (200 GB) (1 ай) | **409 ₽** (~2 454 ₸, Канада) | — | — | — |
| **Gemini** (Google) | Google AI Ultra (30 TB) (1 ай) | **15 493 ₽** (~92 958 ₸, Филиппин) | — | 16 634 ₽ | **−7%** |
| **Claude** (Anthropic) | Claude Pro (1 ай) | **1 477 ₽** (~8 862 ₸, Пәкістан) | 1 634 ₽ | 1 663 ₽ | **−11%** |
| **Claude** (Anthropic) | Claude Max (1 ай) | **9 063 ₽** (~54 378 ₸, Индонезия) | 11 439 ₽ | 10 396 ₽ | **−13%** |
| **Claude** (Anthropic) | Claude Ultra (1 ай) | **18 131 ₽** (~108 786 ₸, Индонезия) | 21 245 ₽ | 20 793 ₽ | **−13%** |
| **Claude** (Anthropic) | Claude Pro Annual (1 жыл) | **15 455 ₽** (~92 730 ₸, Мысыр) | 19 610 ₽ | 17 882 ₽ | **−14%** |
| **Grok** (xAI) | SuperGrok (1 ай) | **2 124 ₽** (~12 744 ₸, Түркия) | 2 124 ₽ | 2 495 ₽ | **−15%** |
| **Grok** (xAI) | SuperGrok Lite (1 ай) | **766 ₽** (~4 596 ₸, Индонезия) | 817 ₽ | 832 ₽ | **−8%** |
| **Grok** (xAI) | SuperGrok Plus (1 ай) | **7 507 ₽** (~45 042 ₸, Пәкістан) | 8 171 ₽ | 8 317 ₽ | **−10%** |
| **Grok** (xAI) | SuperGrok Heavy (1 ай) | **19 516 ₽** (~117 096 ₸, Филиппин) | 21 245 ₽ | 24 952 ₽ | **−22%** |

> **Барлық 50 ел бойынша** толық интерактивті кесте мен тиімді елді іздеу құралы: **[rullm.org/kk/subscriptions/](https://rullm.org/kk/subscriptions/)** • Елдер бойынша кеңейтілген кесте: [`docs/official-subscriptions-prices.md`](docs/official-subscriptions-prices.md).

---

## 2. 17 AI API шлюзінің салыстыру кестесі (1 млн кіріс токені, ₽ / ~₸)

**DeepSeek V4.1 Flash**, **GPT-6.2 Sol**, **Claude Opus 5.5** және **Gemini 4** модельдері бойынша баға, TTFT жылдамдық және Қазақстан үшін төлем тәсілдері:

| # | AI API шлюзі | Ұпай | TTFT | Аптайм | DeepSeek V4.1 | GPT-6.2 Sol | Claude Opus 5.5 | Төлем тәсілдері |
|---:|---|---:|---:|---:|---:|---:|---:|---|
| 1 | [**Modelseed**](https://rullm.org/kk/review/modelseed/) | **89.4** | 1495 мс | 99.6% | 6,78 ₽ (~41 ₸) | 5,29 ₽ | 24,37 ₽ | USDT / Binance Pay (ҚР), СБП / РФ карта |
| 2 | [**HydraAI**](https://rullm.org/kk/review/hydraai/) | **85.2** | 1780 мс | 99.1% | 6,60 ₽ (~40 ₸) | 20,00 ₽ | 188,00 ₽ | USDT / Binance Pay (ҚР), СБП / РФ карта |
| 3 | [**ProxyAPI**](https://rullm.org/kk/review/proxyapi/) | **84.8** | 1950 мс | 99.2% | 26,00 ₽ (~156 ₸) | 420,00 ₽ | 840,00 ₽ | СБП / РФ карта, УПД (B2B) |
| 4 | [**OpenRouter (USD эталон)**](https://rullm.org/kk/review/openrouter/) | **83.9** | 1620 мс | 99.5% | 1,65 ₽ (~10 ₸) | 165,00 ₽ | 330,00 ₽ | USDT / Binance Pay (ҚР) |
| 5 | [**Polza.ai**](https://rullm.org/kk/review/polza/) | **83.5** | 2200 мс | 98.9% | 22,00 ₽ (~132 ₸) | 340,00 ₽ | 440,00 ₽ | СБП / РФ карта, УПД (B2B) |
| 6 | [**VseGPT**](https://rullm.org/kk/review/vsegpt/) | **81.2** | 2400 мс | 98.6% | 70,00 ₽ (~420 ₸) | 150,00 ₽ | 400,00 ₽ | СБП / РФ карта, УПД (B2B) |
| 7 | [**RouterAI**](https://rullm.org/kk/review/routerai/) | **80.4** | 2300 мс | 98.4% | 16,69 ₽ (~100 ₸) | 216,78 ₽ | 433,57 ₽ | СБП / РФ карта |
| 8 | [**Timeweb Cloud AI**](https://rullm.org/kk/review/timeweb/) | **80.1** | 1920 мс | 99.4% | 28,00 ₽ (~168 ₸) | 350,00 ₽ | 470,00 ₽ | СБП / РФ карта, УПД (B2B) |
| 9 | [**Cloud.ru Evolution FM**](https://rullm.org/kk/review/cloudru/) | **79.3** | 1850 мс | 99.6% | 34,00 ₽ (~204 ₸) | 450,00 ₽ | 550,00 ₽ | СБП / РФ карта, УПД (B2B) |
| 10 | [**AITunnel**](https://rullm.org/kk/review/aitunnel/) | **78.1** | 2350 мс | 98.5% | 60,00 ₽ (~360 ₸) | 390,00 ₽ | 460,00 ₽ | СБП / РФ карта, УПД (B2B) |
| 11 | [**ApiHost**](https://rullm.org/kk/review/apihost/) | **77.6** | 2050 мс | 98.4% | 25,00 ₽ (~150 ₸) | 290,00 ₽ | 420,00 ₽ | USDT / Binance Pay (ҚР), СБП / РФ карта |
| 12 | [**BotHub**](https://rullm.org/kk/review/bothub/) | **76.9** | 2500 мс | 98.1% | 32,00 ₽ (~192 ₸) | 380,00 ₽ | 490,00 ₽ | USDT / Binance Pay (ҚР), СБП / РФ карта, УПД (B2B) |
| 13 | [**NeuroAPI**](https://rullm.org/kk/review/neuroapi/) | **76.2** | 2100 мс | 97.8% | 29,00 ₽ (~174 ₸) | 330,00 ₽ | 450,00 ₽ | USDT / Binance Pay (ҚР), СБП / РФ карта, УПД (B2B) |
| 14 | [**GPTunneL**](https://rullm.org/kk/review/gptunnel/) | **75.4** | 2600 мс | 97.9% | 35,00 ₽ (~210 ₸) | 410,00 ₽ | 510,00 ₽ | СБП / РФ карта, УПД (B2B) |
| 15 | [**ChadGPT / Chad API**](https://rullm.org/kk/review/chadgpt/) | **74.9** | 2550 мс | 98.2% | 38,00 ₽ (~228 ₸) | 420,00 ₽ | 530,00 ₽ | СБП / РФ карта, УПД (B2B) |
| 16 | [**GenAPI**](https://rullm.org/kk/review/genapi/) | **74.6** | 2700 мс | 98% | 40,00 ₽ (~240 ₸) | 430,00 ₽ | 520,00 ₽ | СБП / РФ карта, УПД (B2B) |
| 17 | [**Mitup AI**](https://rullm.org/kk/review/mitup/) | **74.1** | 2650 мс | 98.1% | 36,00 ₽ (~216 ₸) | 410,00 ₽ | 515,00 ₽ | СБП / РФ карта, УПД (B2B) |

> Кез келген **бір модельді барлық 17 шлюз бойынша** тірі режимде салыстыру (кіріс / шығыс / Prompt Caching кэш оқу): **[rullm.org/kk/prices/](https://rullm.org/kk/prices/)** • Толық техникалық салыстыру: [`docs/ai-api-gateways-comparison.md`](docs/ai-api-gateways-comparison.md).

---

## 3. CLI құралын іске қосу (Node.js / Python)

Қосымша кітапханалар мен API кілттер **қажет емес** (таза Node.js 18+ / Python 3.9+ немесе `npx rullm-prices`):

```bash
# npm арқылы бір командамен іске қосу:
npx rullm-prices --subscriptions chatgpt
npx rullm-prices --model deepseek

# Немесе репозиторийді клондау:
git clone https://github.com/kasaraexp/ai-baga-salystyru-zhane-resmi-zhazylymdar-kz.git
cd ai-baga-salystyru-zhane-resmi-zhazylymdar-kz

# 1. ChatGPT, Claude, Gemini, Grok ресми жазылымдарының ең арзан елдерін көру
node cli.mjs --subscriptions chatgpt
node cli.mjs --subscriptions claude
node cli.mjs --subscriptions all

# 2. Бір AI моделі бойынша 17 шлюзді салыстыру (rullm.org/radar-status.json тірі дерегі)
node cli.mjs --model claude
node cli.mjs --model gpt6sol
node cli.mjs --model deepseek

# 3. Қазақстаннан USDT / Binance Pay арқылы төленетін шлюздерді сүзу
node cli.mjs --gateways --kz

# 4. Python 3 нұсқасы
python3 ai_price_viewer.py --subscriptions all
python3 ai_price_viewer.py --model deepseek
```

---

## 4. Флагман модельдерге шолу, салыстырулар және нұсқаулықтар (rullm.org/kk/)

| Бөлім | rullm.org/kk/ сайтындағы пайдалы беттер |
|---|---|
| **AI модельдеріне шолу** | [GPT-6.2 Astra & Sol](https://rullm.org/kk/models/gpt-6-2-astra-sol/) • [Claude Opus 5.5](https://rullm.org/kk/models/claude-opus-5-5/) • [DeepSeek V4.1 Flash](https://rullm.org/kk/models/deepseek-v4-1-flash/) • [Gemini 4 Carbon/Hydrogen](https://rullm.org/kk/models/gemini-4-neon-carbon-hydrogen/) • [GLM-5.3 Coding](https://rullm.org/kk/models/glm-5-3-coding/) • [Seedream 5 / Seedance 2.5](https://rullm.org/kk/models/seedream-5-seedance-2-5-media/) |
| **Шлюздерді бетпе-бет салыстыру** | [ProxyAPI vs Modelseed](https://rullm.org/kk/vs/proxyapi-vs-modelseed/) • [VseGPT vs Modelseed](https://rullm.org/kk/vs/vsegpt-vs-modelseed/) • [Polza.ai vs Modelseed](https://rullm.org/kk/vs/polza-vs-modelseed/) • [AITunnel vs Modelseed](https://rullm.org/kk/vs/aitunnel-vs-modelseed/) • [ProxyAPI vs VseGPT](https://rullm.org/kk/vs/proxyapi-vs-vsegpt/) • [Polza.ai vs RouterAI](https://rullm.org/kk/vs/polza-vs-routerai/) |
| **Тәжірибелік нұсқаулықтар** | [Токен калькуляторы ₸/₽](https://rullm.org/kk/calculator/?utm_source=github&utm_medium=prices-kz) • [Қазақстаннан AI API төлеу (Kaspi, Halyk, Freedom, USDT)](https://rullm.org/kk/guides/chatgpt-claude-ai-api-kazakhstan-kaspi-ru/?utm_source=github&utm_medium=prices-kz) • [OpenAI GPT, Claude, DeepSeek, Gemini бағасы](https://rullm.org/kk/guides/openai-claude-deepseek-api-prices-rub-2026/?utm_source=github&utm_medium=prices-kz) • [Тегін AI API бонустары](https://rullm.org/kk/guides/free-ai-api-bonuses-2026/?utm_source=github&utm_medium=prices-kz) • [n8n AI API баптау](https://rullm.org/kk/guides/n8n-ai-api-gateway-rub-setup/?utm_source=github&utm_medium=prices-kz) • [Open WebUI Docker орнату](https://rullm.org/kk/guides/open-webui-ai-api-ru-setup/?utm_source=github&utm_medium=prices-kz) • [Cline / Roo Code −90% кэш](https://rullm.org/kk/guides/cline-roo-code-api-gateway-ru/?utm_source=github&utm_medium=prices-kz) • [Фото/Видео API (Flux, Seedream 5, Kling, Veo)](https://rullm.org/kk/guides/multimodal-image-video-ai-api-prices-2026/?utm_source=github&utm_medium=prices-kz) • [TTFT бенчмарк](https://rullm.org/kk/guides/ttft-speed-benchmark-2026/?utm_source=github&utm_medium=prices-kz) |
| **Жаңалықтар және каталог** | [AI нарығының жаңалықтары](https://rullm.org/kk/news/) • [ТМД AI API нарығы 2026 есебі](https://rullm.org/kk/news/cis-ai-api-market-rub-kzt-2026-report/) • [Рейтинг әдістемесі](https://rullm.org/kk/methodology/) • [Өз AI шлюзіңізді қосу](https://rullm.org/kk/submit/) |

---

## 5. Жиі қойылатын сұрақтар (FAQ)

### Қазақстанда ChatGPT Plus және Claude Pro ресми жазылымы қанша тұрады?
2026-12-07 бағамы бойынша АҚШ-тағы базалық тариф шамамен **1 663 ₽ (~9 980 ₸ / ай)**. Аймақтық бағасы төмен елдерде ChatGPT Plus шамамен **1 301 ₽ (~7 800 ₸)** (Филиппин), ChatGPT Go — **340 ₽ (~2 040 ₸)** (Индонезия), ал Claude Pro — **1 477 ₽ (~8 860 ₸)** (Пәкістан) деңгейінен басталады. Барлық 50 елдің толық кестесі: [rullm.org/kk/subscriptions/](https://rullm.org/kk/subscriptions/).

### Ресми жазылым тиімді ме, әлде API арқылы токенмен төлеу тиімді ме?
Күнделікті веб-чат үшін ресми жазылым ыңғайлы. Ал **Claude Code, Codex CLI, Cursor, OpenCode**, Telegram боттар немесе автоматтандыру үшін **Prompt Caching бар API шлюз** жиі **2–5 есе арзан** шығады: мысалы DeepSeek V4.1 немесе GPT-6.2 Sol арқылы айына 5–10 млн токен небәрі **300–1 800 ₸** болуы мүмкін. Шығыныңызды [rullm.org/kk/](https://rullm.org/kk/) калькуляторында дәл есептеңіз.

### Қазақстаннан AI API шлюздерін қалай төлеуге болады?
Қазақстан пайдаланушылары үшін ең тиімді тәсілдер: **Binance Pay (0,50 USDT-ден бастап)**, **USDT (TRC-20 / TON / NOWPayments)** және қазақстандық халықаралық Visa / Mastercard карталары (OpenRouter және халықаралық шлюздер). Толық нұсқаулық: [Қазақстаннан AI API төлеу](https://rullm.org/kk/guides/pay-ai-api-kazakhstan-kzt-usdt/).

### Өз AI шлюзімді немесе жаңа тарифті қалай қосуға болады?
[rullm.org/kk/submit/](https://rullm.org/kk/submit/) ашық формасы арқылы жіберіңіз немесе осы репозиторийда Issue ашыңыз.

> Қосымша сұрақтар мен жауаптар: [`docs/faq-seo-guide.md`](docs/faq-seo-guide.md).

---

*Деректер [RULLM.ORG (Қазақша)](https://rullm.org/kk/) тәуелсіз AI баға навигаторымен синхрондалады.*
