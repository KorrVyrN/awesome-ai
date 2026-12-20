# Все модели из основной библиотеки Ollama

[← Как выбрать модель](ollama-models.md) · [Рейтинг по задачам](ollama-models.md#model-ranking)

**Снимок на 21 декабря 2026 года: 286 основных карточек** из [Ollama Library](https://ollama.com/library). Одна строка — одна карточка, а не каждый тег. Полный постоянно обновляемый список тегов есть внутри каждой карточки. Сторонние загрузки из [общего поиска](https://ollama.com/search) и ещё не добавленные модели не входят в этот снимок. Краткие описания ниже — редакционная классификация по назначениям и меткам каталога, не результаты тестов.

### Метки стоимости

- **🟢 Локально** — подтверждён локальный тег: за отдельные ответы Ollama не выставляет счёт. Это не обещание, что модель помещается в память, и не разрешение на любое коммерческое использование.
- **☁️ Cloud** — запрос выполняется у провайдера. У облачного тега могут быть бесплатные лимиты, подписка или оплата за использование; точные условия смотри в [тарифах](https://ollama.com/pricing).
- **⚪ Проверить тег** — карточка есть, но стоимость и тип запуска конкретного тега отдельно не проверены. Белая метка означает «не подтверждено», а не «платная».
- **💳 Платно** — если провайдер прямо указывает цену. Не ставим этот значок всем облачным моделям: облако не всегда платное.

У одной модели могут быть **оба варианта**: локальный и облачный. Смотри на выбранный тег, а не только на название семейства.

## Как скачать

1. Установи [Ollama](https://ollama.com/download) один раз. В Windows команды вводят в **PowerShell**, в macOS и Linux — в **Терминале**.
2. Найди модель на этой странице через **Ctrl+F**. Перейди по названию, открой **Tags**, выбери тег и проверь размер, входные данные и наличие пометки **Cloud**. Числа вроде 7B в таблице — параметры модели, **не гигабайты**.
3. `ollama pull имя:тег` скачивает локальные веса, а `ollama run имя:тег` запускает поддерживаемую модель. Например: `ollama run qwen3:4b`. Команды в таблице без тега используют тег по умолчанию. **Чтобы не скачать слишком большую модель, сначала выбери тег в карточке.**
4. Если тег отмечен **Cloud**, обработка удалённая; не считай такой тег скачиваемым. Эмбеддинги, классификаторы и некоторые специальные модели не работают как обычный чат: используй способ из их карточки.

## Разделы

- [Текст и универсальный чат](#general) · 128
- [Модели с рассуждением](#reasoning) · 30
- [Код и помощники разработчика](#coding) · 24
- [Картинки и документы](#vision) · 43
- [Аудио и речь](#audio) · 1
- [Эмбеддинги и поиск](#embedding) · 15
- [Специальные и сторонние модели](#special) · 23
- [Модели с облачной меткой](#cloud) · 22

<a id="general"></a>

## Текст и универсальный чат

Вопросы, тексты, резюме и объяснения.

| Модель | Назначение | Метки / размеры в каталоге | Стоимость | Команда или инструкция |
| --- | --- | --- | --- | --- |
| [alfred](https://ollama.com/library/alfred) | Универсальная текстовая модель: диалог | 40B | ⚪ проверить тег | `ollama pull alfred` |
| [athene-v2](https://ollama.com/library/athene-v2) | Универсальная текстовая модель: задачи по коду, математика и логика | инструменты, 72B | ⚪ проверить тег | `ollama pull athene-v2` |
| [aya](https://ollama.com/library/aya) | Универсальная текстовая модель: несколько языков | 8B, 35B | ⚪ проверить тег | `ollama pull aya` |
| [aya-expanse](https://ollama.com/library/aya-expanse) | Универсальная текстовая модель | инструменты, 8B, 32B | ⚪ проверить тег | `ollama pull aya-expanse` |
| [bespoke-minicheck](https://ollama.com/library/bespoke-minicheck) | Универсальная текстовая модель | 7B | ⚪ проверить тег | `ollama pull bespoke-minicheck` |
| [codebooga](https://ollama.com/library/codebooga) | Универсальная текстовая модель | 34B | ⚪ проверить тег | `ollama pull codebooga` |
| [codeup](https://ollama.com/library/codeup) | Универсальная текстовая модель: задачи по коду | 13B | ⚪ проверить тег | `ollama pull codeup` |
| [cogito](https://ollama.com/library/cogito) | Универсальная текстовая модель | инструменты, 3B, 8B, 14B, 32B, 70B | ⚪ проверить тег | `ollama pull cogito` |
| [cogito-2.1](https://ollama.com/library/cogito-2.1) | Универсальная текстовая модель | 671B | ⚪ проверить тег | `ollama pull cogito-2.1` |
| [command-a](https://ollama.com/library/command-a) | Универсальная текстовая модель | инструменты, 111B | ⚪ проверить тег | `ollama pull command-a` |
| [command-r](https://ollama.com/library/command-r) | Универсальная текстовая модель: работа с длинным вводом | инструменты, 35B | ⚪ проверить тег | `ollama pull command-r` |
| [command-r-plus](https://ollama.com/library/command-r-plus) | Универсальная текстовая модель | инструменты, 104B | ⚪ проверить тег | `ollama pull command-r-plus` |
| [command-r7b](https://ollama.com/library/command-r7b) | Универсальная текстовая модель | инструменты, 7B | ⚪ проверить тег | `ollama pull command-r7b` |
| [command-r7b-arabic](https://ollama.com/library/command-r7b-arabic) | Универсальная текстовая модель: компактный вариант | инструменты, 7B | ⚪ проверить тег | `ollama pull command-r7b-arabic` |
| [dbrx](https://ollama.com/library/dbrx) | Универсальная текстовая модель | 132B | ⚪ проверить тег | `ollama pull dbrx` |
| [deepseek-llm](https://ollama.com/library/deepseek-llm) | Универсальная текстовая модель: семейство DeepSeek | 7B, 67B | ⚪ проверить тег | `ollama pull deepseek-llm` |
| [deepseek-v2](https://ollama.com/library/deepseek-v2) | Универсальная текстовая модель: семейство DeepSeek | 16B, 236B | ⚪ проверить тег | `ollama pull deepseek-v2` |
| [deepseek-v2.5](https://ollama.com/library/deepseek-v2.5) | Универсальная текстовая модель: семейство DeepSeek, задачи по коду, диалог | 236B | ⚪ проверить тег | `ollama pull deepseek-v2.5` |
| [deepseek-v3](https://ollama.com/library/deepseek-v3) | Универсальная текстовая модель: семейство DeepSeek | 671B | ⚪ проверить тег | `ollama pull deepseek-v3` |
| [dolphin-llama3](https://ollama.com/library/dolphin-llama3) | Универсальная текстовая модель: задачи по коду | 8B, 70B | ⚪ проверить тег | `ollama pull dolphin-llama3` |
| [dolphin-mistral](https://ollama.com/library/dolphin-mistral) | Универсальная текстовая модель: задачи по коду, пометка автора о снижении отказов | 7B | ⚪ проверить тег | `ollama pull dolphin-mistral` |
| [dolphin-mixtral](https://ollama.com/library/dolphin-mixtral) | Универсальная текстовая модель: задачи по коду, адаптированная сборка, пометка автора о снижении отказов | 8X22B | ⚪ проверить тег | `ollama pull dolphin-mixtral` |
| [dolphin-phi](https://ollama.com/library/dolphin-phi) | Универсальная текстовая модель: пометка автора о снижении отказов | 2.7B | ⚪ проверить тег | `ollama pull dolphin-phi` |
| [dolphin3](https://ollama.com/library/dolphin3) | Универсальная текстовая модель: задачи по коду, математика и логика, работа с агентами | 8B | ⚪ проверить тег | `ollama pull dolphin3` |
| [duckdb-nsql](https://ollama.com/library/duckdb-nsql) | Универсальная текстовая модель | 7B | ⚪ проверить тег | `ollama pull duckdb-nsql` |
| [everythinglm](https://ollama.com/library/everythinglm) | Универсальная текстовая модель: работа с длинным вводом, пометка автора о снижении отказов | 13B | ⚪ проверить тег | `ollama pull everythinglm` |
| [exaone-deep](https://ollama.com/library/exaone-deep) | Универсальная текстовая модель: задачи по коду, математика и логика | 2.4B, 7.8B, 32B | ⚪ проверить тег | `ollama pull exaone-deep` |
| [exaone3.5](https://ollama.com/library/exaone3.5) | Универсальная текстовая модель | 2.4B, 7.8B, 32B | ⚪ проверить тег | `ollama pull exaone3.5` |
| [falcon](https://ollama.com/library/falcon) | Универсальная текстовая модель: диалог | 7B, 40B, 180B | ⚪ проверить тег | `ollama pull falcon` |
| [falcon2](https://ollama.com/library/falcon2) | Универсальная текстовая модель | 11B | ⚪ проверить тег | `ollama pull falcon2` |
| [falcon3](https://ollama.com/library/falcon3) | Универсальная текстовая модель: задачи по коду, математика и логика | 1B, 3B, 7B, 10B | ⚪ проверить тег | `ollama pull falcon3` |
| [firefunction-v2](https://ollama.com/library/firefunction-v2) | Универсальная текстовая модель | инструменты, 70B | ⚪ проверить тег | `ollama pull firefunction-v2` |
| [functiongemma](https://ollama.com/library/functiongemma) | Универсальная текстовая модель: адаптированная сборка | инструменты, 270M | ⚪ проверить тег | `ollama pull functiongemma` |
| [gemma](https://ollama.com/library/gemma) | Универсальная текстовая модель: семейство Google Gemma, компактный вариант | 2B, 7B | ⚪ проверить тег | `ollama pull gemma` |
| [gemma2](https://ollama.com/library/gemma2) | Универсальная текстовая модель: семейство Google Gemma | 2B, 9B, 27B | ⚪ проверить тег | `ollama pull gemma2` |
| [glm4](https://ollama.com/library/glm4) | Универсальная текстовая модель: семейство Z.ai GLM | 9B | ⚪ проверить тег | `ollama pull glm4` |
| [goliath](https://ollama.com/library/goliath) | Универсальная текстовая модель: адаптированная сборка | смотри карточку | ⚪ проверить тег | `ollama pull goliath` |
| [granite-code](https://ollama.com/library/granite-code) | Универсальная текстовая модель: семейство IBM Granite | 3B, 8B, 20B, 34B | ⚪ проверить тег | `ollama pull granite-code` |
| [granite3-dense](https://ollama.com/library/granite3-dense) | Универсальная текстовая модель: семейство IBM Granite, перевод, задачи по коду, поиск по данным | инструменты, 2B, 8B | ⚪ проверить тег | `ollama pull granite3-dense` |
| [granite3-moe](https://ollama.com/library/granite3-moe) | Универсальная текстовая модель: семейство IBM Granite | инструменты, 1B, 3B | ⚪ проверить тег | `ollama pull granite3-moe` |
| [granite3.1-dense](https://ollama.com/library/granite3.1-dense) | Универсальная текстовая модель: семейство IBM Granite | инструменты, 2B, 8B | ⚪ проверить тег | `ollama pull granite3.1-dense` |
| [granite3.1-moe](https://ollama.com/library/granite3.1-moe) | Универсальная текстовая модель: семейство IBM Granite, работа с длинным вводом | инструменты, 1B, 3B | ⚪ проверить тег | `ollama pull granite3.1-moe` |
| [granite3.2](https://ollama.com/library/granite3.2) | Универсальная текстовая модель: семейство IBM Granite, работа с длинным вводом, адаптированная сборка | инструменты, 2B, 8B | ⚪ проверить тег | `ollama pull granite3.2` |
| [granite3.3](https://ollama.com/library/granite3.3) | Универсальная текстовая модель: семейство IBM Granite, адаптированная сборка | инструменты, 2B, 8B | ⚪ проверить тег | `ollama pull granite3.3` |
| [granite4](https://ollama.com/library/granite4) | Универсальная текстовая модель: семейство IBM Granite | инструменты, 350M, 1B, 3B | ⚪ проверить тег | `ollama pull granite4` |
| [granite4.1](https://ollama.com/library/granite4.1) | Универсальная текстовая модель: семейство IBM Granite, несколько языков, задачи по коду, поиск по данным | инструменты, 3B, 8B, 30B | ⚪ проверить тег | `ollama pull granite4.1` |
| [granite4.2](https://ollama.com/library/granite4.2) | Универсальная текстовая модель: семейство IBM Granite, несколько языков, задачи по коду, поиск по данным | 3B, 8B, 30B | ⚪ проверить тег | `ollama pull granite4.2` |
| [hermes3](https://ollama.com/library/hermes3) | Универсальная текстовая модель | инструменты, 3B, 8B, 70B, 405B | ⚪ проверить тег | `ollama pull hermes3` |
| [internlm2](https://ollama.com/library/internlm2) | Универсальная текстовая модель | 1M, 1.8B, 7B, 20B | ⚪ проверить тег | `ollama pull internlm2` |
| [lfm2](https://ollama.com/library/lfm2) | Универсальная текстовая модель: компактный вариант | инструменты, 24B | ⚪ проверить тег | `ollama pull lfm2` |
| [llama-pro](https://ollama.com/library/llama-pro) | Универсальная текстовая модель: семейство Meta Llama, задачи по коду, математика и логика | смотри карточку | ⚪ проверить тег | `ollama pull llama-pro` |
| [llama2](https://ollama.com/library/llama2) | Универсальная текстовая модель: семейство Meta Llama | 7B, 13B, 70B | ⚪ проверить тег | `ollama pull llama2` |
| [llama2-chinese](https://ollama.com/library/llama2-chinese) | Универсальная текстовая модель: семейство Meta Llama, адаптированная сборка, диалог | 7B, 13B | ⚪ проверить тег | `ollama pull llama2-chinese` |
| [llama3](https://ollama.com/library/llama3) | Универсальная текстовая модель: семейство Meta Llama | 8B, 70B | ⚪ проверить тег | `ollama pull llama3` |
| [llama3-chatqa](https://ollama.com/library/llama3-chatqa) | Универсальная текстовая модель: семейство Meta Llama, поиск по данным | 8B, 70B | ⚪ проверить тег | `ollama pull llama3-chatqa` |
| [llama3-gradient](https://ollama.com/library/llama3-gradient) | Универсальная текстовая модель: семейство Meta Llama | 8B, 70B | ⚪ проверить тег | `ollama pull llama3-gradient` |
| [llama3-groq-tool-use](https://ollama.com/library/llama3-groq-tool-use) | Универсальная текстовая модель: семейство Meta Llama | инструменты, 8B, 70B | ⚪ проверить тег | `ollama pull llama3-groq-tool-use` |
| [llama3.1](https://ollama.com/library/llama3.1) | Универсальная текстовая модель: семейство Meta Llama | инструменты, 8B, 70B, 405B | ⚪ проверить тег | `ollama pull llama3.1` |
| [llama3.2](https://ollama.com/library/llama3.2) | Компактная текстовая линейка Meta: семейство Meta Llama, компактный вариант | инструменты, 1B, 3B | 🟢 локальный тег | `ollama pull llama3.2` |
| [llama3.3](https://ollama.com/library/llama3.3) | Универсальная текстовая модель: семейство Meta Llama | инструменты, 70B | ⚪ проверить тег | `ollama pull llama3.3` |
| [llama4](https://ollama.com/library/llama4) | Универсальная текстовая модель: семейство Meta Llama | смотри карточку | ⚪ проверить тег | `ollama pull llama4` |
| [marco-o1](https://ollama.com/library/marco-o1) | Универсальная текстовая модель | 7B | ⚪ проверить тег | `ollama pull marco-o1` |
| [mathstral](https://ollama.com/library/mathstral) | Универсальная текстовая модель: математика и логика | 7B | ⚪ проверить тег | `ollama pull mathstral` |
| [meditron](https://ollama.com/library/meditron) | Универсальная текстовая модель | 7B, 70B | ⚪ проверить тег | `ollama pull meditron` |
| [medllama2](https://ollama.com/library/medllama2) | Универсальная текстовая модель: адаптированная сборка | 7B | ⚪ проверить тег | `ollama pull medllama2` |
| [megadolphin](https://ollama.com/library/megadolphin) | Универсальная текстовая модель | 120B | ⚪ проверить тег | `ollama pull megadolphin` |
| [mistral](https://ollama.com/library/mistral) | Универсальная текстовая модель: семейство Mistral AI | инструменты, 7B | ⚪ проверить тег | `ollama pull mistral` |
| [mistral-large](https://ollama.com/library/mistral-large) | Универсальная текстовая модель: семейство Mistral AI, задачи по коду, математика и логика, работа с длинным вводом | инструменты, 123B | ⚪ проверить тег | `ollama pull mistral-large` |
| [mistral-nemo](https://ollama.com/library/mistral-nemo) | Универсальная текстовая модель: семейство Mistral AI | инструменты, 12B | ⚪ проверить тег | `ollama pull mistral-nemo` |
| [mistral-openorca](https://ollama.com/library/mistral-openorca) | Универсальная текстовая модель: семейство Mistral AI, адаптированная сборка | 7B | ⚪ проверить тег | `ollama pull mistral-openorca` |
| [mistral-small](https://ollama.com/library/mistral-small) | Универсальная текстовая модель: семейство Mistral AI, компактный вариант | инструменты, 22B, 24B | ⚪ проверить тег | `ollama pull mistral-small` |
| [mistrallite](https://ollama.com/library/mistrallite) | Универсальная текстовая модель: семейство Mistral AI, адаптированная сборка | 7B | ⚪ проверить тег | `ollama pull mistrallite` |
| [mixtral](https://ollama.com/library/mixtral) | Универсальная текстовая модель: семейство Mistral AI | 8X22B | ⚪ проверить тег | `ollama pull mixtral` |
| [nemotron](https://ollama.com/library/nemotron) | Универсальная текстовая модель: семейство NVIDIA Nemotron | инструменты, 70B | ⚪ проверить тег | `ollama pull nemotron` |
| [nemotron-mini](https://ollama.com/library/nemotron-mini) | Универсальная текстовая модель: семейство NVIDIA Nemotron, поиск по данным, компактный вариант | инструменты, 4B | ⚪ проверить тег | `ollama pull nemotron-mini` |
| [neural-chat](https://ollama.com/library/neural-chat) | Универсальная текстовая модель: адаптированная сборка | 7B | ⚪ проверить тег | `ollama pull neural-chat` |
| [nexusraven](https://ollama.com/library/nexusraven) | Универсальная текстовая модель | 13B | ⚪ проверить тег | `ollama pull nexusraven` |
| [notus](https://ollama.com/library/notus) | Универсальная текстовая модель: адаптированная сборка, диалог | 7B | ⚪ проверить тег | `ollama pull notus` |
| [notux](https://ollama.com/library/notux) | Универсальная текстовая модель: адаптированная сборка | смотри карточку | ⚪ проверить тег | `ollama pull notux` |
| [nous-hermes](https://ollama.com/library/nous-hermes) | Универсальная текстовая модель | 7B, 13B | ⚪ проверить тег | `ollama pull nous-hermes` |
| [nous-hermes2](https://ollama.com/library/nous-hermes2) | Универсальная текстовая модель: задачи по коду | 10.7B, 34B | ⚪ проверить тег | `ollama pull nous-hermes2` |
| [nous-hermes2-mixtral](https://ollama.com/library/nous-hermes2-mixtral) | Универсальная текстовая модель | смотри карточку | ⚪ проверить тег | `ollama pull nous-hermes2-mixtral` |
| [nuextract](https://ollama.com/library/nuextract) | Универсальная текстовая модель: адаптированная сборка | 3.8B | ⚪ проверить тег | `ollama pull nuextract` |
| [olmo2](https://ollama.com/library/olmo2) | Универсальная текстовая модель: семейство Ai2 | 7B, 13B | ⚪ проверить тег | `ollama pull olmo2` |
| [open-orca-platypus2](https://ollama.com/library/open-orca-platypus2) | Универсальная текстовая модель: задачи по коду, диалог | 13B | ⚪ проверить тег | `ollama pull open-orca-platypus2` |
| [openchat](https://ollama.com/library/openchat) | Универсальная текстовая модель | 7B | ⚪ проверить тег | `ollama pull openchat` |
| [openhermes](https://ollama.com/library/openhermes) | Универсальная текстовая модель: адаптированная сборка | смотри карточку | ⚪ проверить тег | `ollama pull openhermes` |
| [orca-mini](https://ollama.com/library/orca-mini) | Универсальная текстовая модель | 3B, 7B, 13B, 70B | ⚪ проверить тег | `ollama pull orca-mini` |
| [orca2](https://ollama.com/library/orca2) | Универсальная текстовая модель: адаптированная сборка | 7B, 13B | ⚪ проверить тег | `ollama pull orca2` |
| [phi](https://ollama.com/library/phi) | Универсальная текстовая модель: семейство Microsoft Phi | 2.7B | ⚪ проверить тег | `ollama pull phi` |
| [phi3](https://ollama.com/library/phi3) | Универсальная текстовая модель: семейство Microsoft Phi, компактный вариант | 3.8B, 14B | ⚪ проверить тег | `ollama pull phi3` |
| [phi3.5](https://ollama.com/library/phi3.5) | Универсальная текстовая модель: семейство Microsoft Phi, компактный вариант | 3.8B | ⚪ проверить тег | `ollama pull phi3.5` |
| [phi4](https://ollama.com/library/phi4) | Универсальная текстовая модель: семейство Microsoft Phi | 14B | ⚪ проверить тег | `ollama pull phi4` |
| [phi4-mini](https://ollama.com/library/phi4-mini) | Универсальная текстовая модель: семейство Microsoft Phi, несколько языков, математика и логика | инструменты, 3.8B | ⚪ проверить тег | `ollama pull phi4-mini` |
| [phi4-mini-reasoning](https://ollama.com/library/phi4-mini-reasoning) | Универсальная текстовая модель: семейство Microsoft Phi, компактный вариант | 3.8B | ⚪ проверить тег | `ollama pull phi4-mini-reasoning` |
| [phi4-reasoning](https://ollama.com/library/phi4-reasoning) | Универсальная текстовая модель: семейство Microsoft Phi | 14B | ⚪ проверить тег | `ollama pull phi4-reasoning` |
| [qwen](https://ollama.com/library/qwen) | Универсальная текстовая модель: линейка Alibaba Qwen | 0.5B, 1.8B, 4B, 7B, 14B, 32B, 72B, 110B | ⚪ проверить тег | `ollama pull qwen` |
| [qwen2](https://ollama.com/library/qwen2) | Универсальная текстовая модель: линейка Alibaba Qwen | инструменты, 0.5B, 1.5B, 7B, 72B | ⚪ проверить тег | `ollama pull qwen2` |
| [qwen2.5](https://ollama.com/library/qwen2.5) | Универсальная текстовая модель: линейка Alibaba Qwen, несколько языков | инструменты, 0.5B, 1.5B, 3B, 7B, 14B, 32B, 72B | ⚪ проверить тег | `ollama pull qwen2.5` |
| [qwq](https://ollama.com/library/qwq) | Универсальная текстовая модель | инструменты, 32B | ⚪ проверить тег | `ollama pull qwq` |
| [r1-1776](https://ollama.com/library/r1-1776) | Универсальная текстовая модель | 70B, 671B | ⚪ проверить тег | `ollama pull r1-1776` |
| [reader-lm](https://ollama.com/library/reader-lm) | Универсальная текстовая модель | 0.5B, 1.5B | ⚪ проверить тег | `ollama pull reader-lm` |
| [reflection](https://ollama.com/library/reflection) | Универсальная текстовая модель | 70B | ⚪ проверить тег | `ollama pull reflection` |
| [rnj-1](https://ollama.com/library/rnj-1) | Универсальная текстовая модель | инструменты, 8B | ⚪ проверить тег | `ollama pull rnj-1` |
| [sailor2](https://ollama.com/library/sailor2) | Универсальная текстовая модель: несколько языков | 1B, 8B, 20B | ⚪ проверить тег | `ollama pull sailor2` |
| [samantha-mistral](https://ollama.com/library/samantha-mistral) | Универсальная текстовая модель: диалог | 7B | ⚪ проверить тег | `ollama pull samantha-mistral` |
| [shieldgemma](https://ollama.com/library/shieldgemma) | Универсальная текстовая модель | 2B, 9B, 27B | ⚪ проверить тег | `ollama pull shieldgemma` |
| [smallthinker](https://ollama.com/library/smallthinker) | Универсальная текстовая модель: адаптированная сборка, компактный вариант | 3B | ⚪ проверить тег | `ollama pull smallthinker` |
| [smollm](https://ollama.com/library/smollm) | Универсальная текстовая модель: семейство Hugging Face SmolLM, компактный вариант | 135M, 360M, 1.7B | ⚪ проверить тег | `ollama pull smollm` |
| [smollm2](https://ollama.com/library/smollm2) | Универсальная текстовая модель: семейство Hugging Face SmolLM, компактный вариант | инструменты, 135M, 360M, 1.7B | ⚪ проверить тег | `ollama pull smollm2` |
| [solar](https://ollama.com/library/solar) | Универсальная текстовая модель: компактный вариант, диалог | 10.7B | ⚪ проверить тег | `ollama pull solar` |
| [solar-pro](https://ollama.com/library/solar-pro) | Универсальная текстовая модель | 22B | ⚪ проверить тег | `ollama pull solar-pro` |
| [stable-beluga](https://ollama.com/library/stable-beluga) | Универсальная текстовая модель: адаптированная сборка | 7B, 13B, 70B | ⚪ проверить тег | `ollama pull stable-beluga` |
| [stablelm-zephyr](https://ollama.com/library/stablelm-zephyr) | Универсальная текстовая модель: компактный вариант, диалог | 3B | ⚪ проверить тег | `ollama pull stablelm-zephyr` |
| [stablelm2](https://ollama.com/library/stablelm2) | Универсальная текстовая модель: несколько языков | 1.6B, 12B | ⚪ проверить тег | `ollama pull stablelm2` |
| [starling-lm](https://ollama.com/library/starling-lm) | Универсальная текстовая модель | 7B | ⚪ проверить тег | `ollama pull starling-lm` |
| [tinydolphin](https://ollama.com/library/tinydolphin) | Универсальная текстовая модель | 1.1B | ⚪ проверить тег | `ollama pull tinydolphin` |
| [tinyllama](https://ollama.com/library/tinyllama) | Универсальная текстовая модель: компактный вариант | 1.1B | ⚪ проверить тег | `ollama pull tinyllama` |
| [tulu3](https://ollama.com/library/tulu3) | Универсальная текстовая модель | 8B, 70B | ⚪ проверить тег | `ollama pull tulu3` |
| [vicuna](https://ollama.com/library/vicuna) | Универсальная текстовая модель: диалог | 7B, 13B, 33B | ⚪ проверить тег | `ollama pull vicuna` |
| [wizard-vicuna](https://ollama.com/library/wizard-vicuna) | Универсальная текстовая модель | 13B | ⚪ проверить тег | `ollama pull wizard-vicuna` |
| [wizardlm](https://ollama.com/library/wizardlm) | Универсальная текстовая модель | смотри карточку | ⚪ проверить тег | `ollama pull wizardlm` |
| [wizardlm2](https://ollama.com/library/wizardlm2) | Универсальная текстовая модель: несколько языков, диалог, работа с агентами | 7B, 8X22B | ⚪ проверить тег | `ollama pull wizardlm2` |
| [xwinlm](https://ollama.com/library/xwinlm) | Универсальная текстовая модель | 7B, 13B | ⚪ проверить тег | `ollama pull xwinlm` |
| [yarn-llama2](https://ollama.com/library/yarn-llama2) | Универсальная текстовая модель | 7B, 13B | ⚪ проверить тег | `ollama pull yarn-llama2` |
| [yarn-mistral](https://ollama.com/library/yarn-mistral) | Универсальная текстовая модель | 7B | ⚪ проверить тег | `ollama pull yarn-mistral` |
| [yi](https://ollama.com/library/yi) | Универсальная текстовая модель | 6B, 9B, 34B | ⚪ проверить тег | `ollama pull yi` |
| [zephyr](https://ollama.com/library/zephyr) | Универсальная текстовая модель: адаптированная сборка, диалог | 7B, 141B | ⚪ проверить тег | `ollama pull zephyr` |

<a id="reasoning"></a>

## Модели с рассуждением

Математика, логика и задачи, где нужен разбор по шагам.

| Модель | Назначение | Метки / размеры в каталоге | Стоимость | Команда или инструкция |
| --- | --- | --- | --- | --- |
| [deepscaler](https://ollama.com/library/deepscaler) | Модель для многошаговых задач: математика и логика, адаптированная сборка | 1.5B | ⚪ проверить тег | `ollama pull deepscaler` |
| [deepseek-r1](https://ollama.com/library/deepseek-r1) | Модель для многошаговых задач: семейство DeepSeek | инструменты, рассуждение, 1.5B, 7B, 8B, 14B, 32B, 70B, 671B | 🟢 локальный тег | `ollama pull deepseek-r1` |
| [deepseek-v3.1](https://ollama.com/library/deepseek-v3.1) | Модель для многошаговых задач: семейство DeepSeek | инструменты, рассуждение, 671B | ⚪ проверить тег | `ollama pull deepseek-v3.1` |
| [flint](https://ollama.com/library/flint) | Модель для многошаговых задач: задачи по коду, работа с агентами | инструменты, рассуждение, 40B | ⚪ проверить тег | `ollama pull flint` |
| [flint-1.1](https://ollama.com/library/flint-1.1) | Модель для многошаговых задач: задачи по коду, работа с длинным вводом, работа с агентами | инструменты, рассуждение | ⚪ проверить тег | `ollama pull flint-1.1` |
| [glm-4.7-flash](https://ollama.com/library/glm-4.7-flash) | Модель для многошаговых задач: семейство Z.ai GLM, компактный вариант | инструменты, рассуждение | ⚪ проверить тег | `ollama pull glm-4.7-flash` |
| [gpt-oss](https://ollama.com/library/gpt-oss) | Модель для многошаговых задач: семейство OpenAI gpt-oss, задачи по коду, работа с агентами | инструменты, рассуждение, есть облачный режим, 20B, 120B | ☁️ Cloud · тариф отдельно | `ollama pull gpt-oss` |
| [laguna-s-2.1](https://ollama.com/library/laguna-s-2.1) | Модель для многошаговых задач: работа с длинным вводом | инструменты, рассуждение | ⚪ проверить тег | `ollama pull laguna-s-2.1` |
| [laguna-xs-2.1](https://ollama.com/library/laguna-xs-2.1) | Модель для многошаговых задач: задачи по коду, работа с длинным вводом, работа с агентами | инструменты, рассуждение | ⚪ проверить тег | `ollama pull laguna-xs-2.1` |
| [laguna-xs.2](https://ollama.com/library/laguna-xs.2) | Модель для многошаговых задач: задачи по коду, работа с длинным вводом, работа с агентами | инструменты, рассуждение | ⚪ проверить тег | `ollama pull laguna-xs.2` |
| [lfm2.5](https://ollama.com/library/lfm2.5) | Модель для многошаговых задач | инструменты, рассуждение, 8B, 24B | ⚪ проверить тег | `ollama pull lfm2.5` |
| [lfm2.5-thinking](https://ollama.com/library/lfm2.5-thinking) | Модель для многошаговых задач: компактный вариант | инструменты, рассуждение, 1.2B | ⚪ проверить тег | `ollama pull lfm2.5-thinking` |
| [lfm3](https://ollama.com/library/lfm3) | Модель для многошаговых задач: работа с агентами | инструменты, рассуждение, 1.7B | ⚪ проверить тег | `ollama pull lfm3` |
| [magistral](https://ollama.com/library/magistral) | Модель для многошаговых задач: семейство Mistral AI, компактный вариант | инструменты, рассуждение, 24B | ⚪ проверить тег | `ollama pull magistral` |
| [mistral-5-flash](https://ollama.com/library/mistral-5-flash) | Модель для многошаговых задач: семейство Mistral AI, задачи по коду, работа с агентами | инструменты, рассуждение | ⚪ проверить тег | `ollama pull mistral-5-flash` |
| [mistral-5-nano](https://ollama.com/library/mistral-5-nano) | Модель для многошаговых задач: семейство Mistral AI | инструменты, рассуждение | ⚪ проверить тег | `ollama pull mistral-5-nano` |
| [nemotron-3-nano](https://ollama.com/library/nemotron-3-nano) | Модель для многошаговых задач: семейство NVIDIA Nemotron, работа с агентами | инструменты, рассуждение, 4B, 30B | ⚪ проверить тег | `ollama pull nemotron-3-nano` |
| [nemotron-3-super](https://ollama.com/library/nemotron-3-super) | Модель для многошаговых задач: семейство NVIDIA Nemotron, работа с агентами | инструменты, рассуждение, есть облачный режим, 120B | ☁️ Cloud · тариф отдельно | `ollama pull nemotron-3-super` |
| [nemotron-3.5-lightning](https://ollama.com/library/nemotron-3.5-lightning) | Модель для многошаговых задач: семейство NVIDIA Nemotron, работа с агентами | инструменты, рассуждение, 30B | ⚪ проверить тег | `ollama pull nemotron-3.5-lightning` |
| [nemotron-cascade-2](https://ollama.com/library/nemotron-cascade-2) | Модель для многошаговых задач: семейство NVIDIA Nemotron, работа с агентами | инструменты, рассуждение, 30B | ⚪ проверить тег | `ollama pull nemotron-cascade-2` |
| [north-mini-code-1.0](https://ollama.com/library/north-mini-code-1.0) | Модель для многошаговых задач: работа с агентами | инструменты, рассуждение | ⚪ проверить тег | `ollama pull north-mini-code-1.0` |
| [olmo-3](https://ollama.com/library/olmo-3) | Модель для многошаговых задач: семейство Ai2 | инструменты, рассуждение, 7B, 32B | ⚪ проверить тег | `ollama pull olmo-3` |
| [olmo-3.1](https://ollama.com/library/olmo-3.1) | Модель для многошаговых задач: семейство Ai2 | инструменты, рассуждение, 32B | ⚪ проверить тег | `ollama pull olmo-3.1` |
| [openthinker](https://ollama.com/library/openthinker) | Модель для многошаговых задач | 7B, 32B | ⚪ проверить тег | `ollama pull openthinker` |
| [ornith](https://ollama.com/library/ornith) | Модель для многошаговых задач: задачи по коду, работа с агентами | инструменты, рассуждение, 9B, 35B | ⚪ проверить тег | `ollama pull ornith` |
| [qwen2-math](https://ollama.com/library/qwen2-math) | Модель для многошаговых задач: линейка Alibaba Qwen, математика и логика | 1.5B, 7B, 72B | ⚪ проверить тег | `ollama pull qwen2-math` |
| [qwen3](https://ollama.com/library/qwen3) | Текстовая линейка от компактных моделей до 235B: линейка Alibaba Qwen | инструменты, рассуждение, 0.6B, 1.7B, 4B, 8B, 14B, 30B, 32B, 235B | 🟢 локальный тег | `ollama pull qwen3` |
| [qwen3-next](https://ollama.com/library/qwen3-next) | Модель для многошаговых задач: линейка Alibaba Qwen | инструменты, рассуждение, 80B | 🟢 локальный тег | `ollama pull qwen3-next` |
| [ripple-preview](https://ollama.com/library/ripple-preview) | Модель для многошаговых задач: задачи по коду, работа с агентами | инструменты, рассуждение, 65B | ⚪ проверить тег | `ollama pull ripple-preview` |
| [wizard-math](https://ollama.com/library/wizard-math) | Модель для многошаговых задач: математика и логика | 7B, 13B, 70B | ⚪ проверить тег | `ollama pull wizard-math` |

<a id="coding"></a>

## Код и помощники разработчика

Генерация, разбор и исправление кода.

| Модель | Назначение | Метки / размеры в каталоге | Стоимость | Команда или инструкция |
| --- | --- | --- | --- | --- |
| [codegeex4](https://ollama.com/library/codegeex4) | Помощник для кода: задачи по коду | 9B | ⚪ проверить тег | `ollama pull codegeex4` |
| [codegemma](https://ollama.com/library/codegemma) | Помощник для кода: задачи по коду, математика и логика, компактный вариант | 2B, 7B | ⚪ проверить тег | `ollama pull codegemma` |
| [codellama](https://ollama.com/library/codellama) | Помощник для кода | 7B, 13B, 34B, 70B | ⚪ проверить тег | `ollama pull codellama` |
| [codeqwen](https://ollama.com/library/codeqwen) | Помощник для кода | 7B | ⚪ проверить тег | `ollama pull codeqwen` |
| [codestral](https://ollama.com/library/codestral) | Помощник для кода: семейство Mistral AI, задачи по коду | 22B | ⚪ проверить тег | `ollama pull codestral` |
| [deepcoder](https://ollama.com/library/deepcoder) | Помощник для кода | 1.5B, 14B | ⚪ проверить тег | `ollama pull deepcoder` |
| [deepseek-coder](https://ollama.com/library/deepseek-coder) | Помощник для кода: семейство DeepSeek, задачи по коду | 1.3B, 6.7B, 33B | ⚪ проверить тег | `ollama pull deepseek-coder` |
| [deepseek-coder-v2](https://ollama.com/library/deepseek-coder-v2) | Помощник для кода: семейство DeepSeek | 16B, 236B | ⚪ проверить тег | `ollama pull deepseek-coder-v2` |
| [devstral](https://ollama.com/library/devstral) | Помощник для кода: семейство Mistral AI, задачи по коду, работа с агентами | инструменты, 24B | ⚪ проверить тег | `ollama pull devstral` |
| [devstral-2](https://ollama.com/library/devstral-2) | Помощник для кода: семейство Mistral AI, работа с агентами | инструменты, 123B | ⚪ проверить тег | `ollama pull devstral-2` |
| [devstral-small-2](https://ollama.com/library/devstral-small-2) | Помощник для кода: семейство Mistral AI, работа с агентами | картинки, инструменты, 24B | ⚪ проверить тег | `ollama pull devstral-small-2` |
| [dolphincoder](https://ollama.com/library/dolphincoder) | Помощник для кода: задачи по коду, пометка автора о снижении отказов | 7B, 15B | ⚪ проверить тег | `ollama pull dolphincoder` |
| [magicoder](https://ollama.com/library/magicoder) | Помощник для кода | 7B | ⚪ проверить тег | `ollama pull magicoder` |
| [opencoder](https://ollama.com/library/opencoder) | Помощник для кода: диалог | 1.5B, 8B | ⚪ проверить тег | `ollama pull opencoder` |
| [phind-codellama](https://ollama.com/library/phind-codellama) | Помощник для кода: семейство Microsoft Phi, задачи по коду | 34B | ⚪ проверить тег | `ollama pull phind-codellama` |
| [qwen2.5-coder](https://ollama.com/library/qwen2.5-coder) | Помощник для кода: линейка Alibaba Qwen, задачи по коду | инструменты, 0.5B, 1.5B, 3B, 7B, 14B, 32B | 🟢 локальный тег | `ollama pull qwen2.5-coder` |
| [qwen3-coder](https://ollama.com/library/qwen3-coder) | Помощник для кода: линейка Alibaba Qwen, задачи по коду, работа с длинным вводом, работа с агентами | инструменты, 30B, 480B | 🟢 локальный тег | `ollama pull qwen3-coder` |
| [qwen3-coder-next](https://ollama.com/library/qwen3-coder-next) | Помощник для кода: линейка Alibaba Qwen, задачи по коду, работа с агентами | инструменты | 🟢 локальный тег | `ollama pull qwen3-coder-next` |
| [sqlcoder](https://ollama.com/library/sqlcoder) | Помощник для кода: задачи по коду | 7B, 15B | ⚪ проверить тег | `ollama pull sqlcoder` |
| [stable-code](https://ollama.com/library/stable-code) | Помощник для кода: задачи по коду | 3B | ⚪ проверить тег | `ollama pull stable-code` |
| [starcoder](https://ollama.com/library/starcoder) | Помощник для кода: задачи по коду | 1B, 3B, 7B, 15B | ⚪ проверить тег | `ollama pull starcoder` |
| [starcoder2](https://ollama.com/library/starcoder2) | Помощник для кода | 3B, 7B, 15B | ⚪ проверить тег | `ollama pull starcoder2` |
| [wizardcoder](https://ollama.com/library/wizardcoder) | Помощник для кода: задачи по коду | 33B | ⚪ проверить тег | `ollama pull wizardcoder` |
| [yi-coder](https://ollama.com/library/yi-coder) | Помощник для кода: задачи по коду | 1.5B, 9B | ⚪ проверить тег | `ollama pull yi-coder` |

<a id="vision"></a>

## Картинки и документы

Работа со скриншотами, фотографиями и документами.

| Модель | Назначение | Метки / размеры в каталоге | Стоимость | Команда или инструкция |
| --- | --- | --- | --- | --- |
| [bakllava](https://ollama.com/library/bakllava) | Модель для визуального ввода | картинки, 7B | ⚪ проверить тег | `ollama pull bakllava` |
| [bonsai-2](https://ollama.com/library/bonsai-2) | Модель для визуального ввода | картинки, инструменты, рассуждение, 2B, 4B, 9B, 27B | ⚪ проверить тег | `ollama pull bonsai-2` |
| [deepseek-ocr](https://ollama.com/library/deepseek-ocr) | Модель для визуального ввода: семейство DeepSeek, чтение документов | картинки, 3B | ⚪ проверить тег | `ollama pull deepseek-ocr` |
| [gemma3](https://ollama.com/library/gemma3) | Модель для визуального ввода: семейство Google Gemma | картинки, 270M, 1B, 4B, 12B, 27B | 🟢 локальный тег | `ollama pull gemma3` |
| [gemma3n](https://ollama.com/library/gemma3n) | Модель для визуального ввода: семейство Google Gemma | картинки, E2B, E4B | ⚪ проверить тег | `ollama pull gemma3n` |
| [gemma4](https://ollama.com/library/gemma4) | Модели Google для текста и изображений: семейство Google Gemma, задачи по коду, работа с агентами | картинки, инструменты, рассуждение, аудио, есть облачный режим, E2B, E4B, 12B, 26B, 31B | 🟢 локальный тег / ☁️ облачный тег | `ollama pull gemma4` |
| [glm-ocr](https://ollama.com/library/glm-ocr) | Извлекает текст и структуру из документов: семейство Z.ai GLM, чтение документов | картинки, инструменты | ⚪ проверить тег | `ollama pull glm-ocr` |
| [granite3.2-vision](https://ollama.com/library/granite3.2-vision) | Модель для визуального ввода: семейство IBM Granite, чтение документов, компактный вариант | картинки, инструменты, 2B | ⚪ проверить тег | `ollama pull granite3.2-vision` |
| [inkling-2-mini](https://ollama.com/library/inkling-2-mini) | Модель для визуального ввода: компактный вариант | картинки, инструменты, рассуждение | ⚪ проверить тег | `ollama pull inkling-2-mini` |
| [lfm3-audio](https://ollama.com/library/lfm3-audio) | Модель для визуального ввода: компактный вариант | картинки, инструменты, аудио, 2B | ⚪ проверить тег | `ollama pull lfm3-audio` |
| [lfm3-omni](https://ollama.com/library/lfm3-omni) | Модель для визуального ввода | картинки, инструменты, аудио, 2B | ⚪ проверить тег | `ollama pull lfm3-omni` |
| [lfm3-vl](https://ollama.com/library/lfm3-vl) | Модель для визуального ввода: компактный вариант | картинки, инструменты, рассуждение, 2B | ⚪ проверить тег | `ollama pull lfm3-vl` |
| [llama3.2-vision](https://ollama.com/library/llama3.2-vision) | Модель для визуального ввода: семейство Meta Llama | картинки, 11B, 90B | ⚪ проверить тег | `ollama pull llama3.2-vision` |
| [llava](https://ollama.com/library/llava) | Модель для визуального ввода | картинки, 7B, 13B, 34B | ⚪ проверить тег | `ollama pull llava` |
| [llava-llama3](https://ollama.com/library/llava-llama3) | Модель для визуального ввода: адаптированная сборка | картинки, 8B | ⚪ проверить тег | `ollama pull llava-llama3` |
| [llava-phi3](https://ollama.com/library/llava-phi3) | Модель для визуального ввода: адаптированная сборка, компактный вариант | картинки, 3.8B | ⚪ проверить тег | `ollama pull llava-phi3` |
| [medgemma](https://ollama.com/library/medgemma) | Модель для визуального ввода | картинки, 4B, 27B | ⚪ проверить тег | `ollama pull medgemma` |
| [medgemma1.5](https://ollama.com/library/medgemma1.5) | Модель для визуального ввода | картинки, 4B | ⚪ проверить тег | `ollama pull medgemma1.5` |
| [medgemma2](https://ollama.com/library/medgemma2) | Модель для визуального ввода | картинки, инструменты, рассуждение, аудио, E4B, 26B | ⚪ проверить тег | `ollama pull medgemma2` |
| [mimo-v2.6](https://ollama.com/library/mimo-v2.6) | Модель для визуального ввода: работа с агентами | картинки, инструменты, рассуждение, 9B | ⚪ проверить тег | `ollama pull mimo-v2.6` |
| [minicpm-v](https://ollama.com/library/minicpm-v) | Модель для визуального ввода | картинки, 8B | ⚪ проверить тег | `ollama pull minicpm-v` |
| [minicpm-v4.5](https://ollama.com/library/minicpm-v4.5) | Модель для визуального ввода | картинки, 8B | ⚪ проверить тег | `ollama pull minicpm-v4.5` |
| [minicpm-v4.6](https://ollama.com/library/minicpm-v4.6) | Модель для визуального ввода | картинки, 1B | ⚪ проверить тег | `ollama pull minicpm-v4.6` |
| [ministral-3](https://ollama.com/library/ministral-3) | Модель для визуального ввода | картинки, инструменты, 3B, 8B, 14B | ⚪ проверить тег | `ollama pull ministral-3` |
| [mistral-medium-3.5](https://ollama.com/library/mistral-medium-3.5) | Модель для визуального ввода: семейство Mistral AI, задачи по коду | картинки, инструменты, рассуждение, 128B | ⚪ проверить тег | `ollama pull mistral-medium-3.5` |
| [mistral-small3.1](https://ollama.com/library/mistral-small3.1) | Модель для визуального ввода: семейство Mistral AI, работа с длинным вводом, компактный вариант | картинки, инструменты, 24B | ⚪ проверить тег | `ollama pull mistral-small3.1` |
| [mistral-small3.2](https://ollama.com/library/mistral-small3.2) | Модель для визуального ввода: семейство Mistral AI, компактный вариант | картинки, инструменты, 24B | ⚪ проверить тег | `ollama pull mistral-small3.2` |
| [molmo3](https://ollama.com/library/molmo3) | Модель для визуального ввода: семейство Ai2 | картинки, 4B, 8B | ⚪ проверить тег | `ollama pull molmo3` |
| [molmoweb2](https://ollama.com/library/molmoweb2) | Модель для визуального ввода: семейство Ai2, работа с агентами | картинки, 2B, 4B, 9B, 27B | ⚪ проверить тег | `ollama pull molmoweb2` |
| [moondream](https://ollama.com/library/moondream) | Модель для визуального ввода: компактный вариант | картинки, 1.8B | ⚪ проверить тег | `ollama pull moondream` |
| [muse-glimmer](https://ollama.com/library/muse-glimmer) | Модель для визуального ввода: работа с агентами | картинки, инструменты, рассуждение, 30B | ⚪ проверить тег | `ollama pull muse-glimmer` |
| [muse-glimmer-1.5](https://ollama.com/library/muse-glimmer-1.5) | Модель для визуального ввода: задачи по коду, работа с агентами | картинки, инструменты, рассуждение, 30B | ⚪ проверить тег | `ollama pull muse-glimmer-1.5` |
| [nemotron-3.5-bolt](https://ollama.com/library/nemotron-3.5-bolt) | Модель для визуального ввода: семейство NVIDIA Nemotron, задачи по коду, компактный вариант | картинки, инструменты, рассуждение, аудио, E2B, E4B | ⚪ проверить тег | `ollama pull nemotron-3.5-bolt` |
| [nemotron-3.5-super](https://ollama.com/library/nemotron-3.5-super) | Модель для визуального ввода: семейство NVIDIA Nemotron, чтение документов, задачи по коду | картинки, инструменты, рассуждение, 120B | ⚪ проверить тег | `ollama pull nemotron-3.5-super` |
| [nemotron3](https://ollama.com/library/nemotron3) | Модель для визуального ввода: семейство NVIDIA Nemotron | картинки, инструменты, рассуждение, аудио, 33B | ⚪ проверить тег | `ollama pull nemotron3` |
| [ornith-1.5](https://ollama.com/library/ornith-1.5) | Модель для визуального ввода | картинки, инструменты, рассуждение, 9B, 35B, 122B, 397B | ⚪ проверить тег | `ollama pull ornith-1.5` |
| [qwen2.5vl](https://ollama.com/library/qwen2.5vl) | Модель для визуального ввода: линейка Alibaba Qwen | картинки, 3B, 7B, 32B, 72B | ⚪ проверить тег | `ollama pull qwen2.5vl` |
| [qwen3-vl](https://ollama.com/library/qwen3-vl) | Модель для визуального ввода: линейка Alibaba Qwen | картинки, инструменты, рассуждение, 2B, 4B, 8B, 30B, 32B, 235B | 🟢 локальный тег | `ollama pull qwen3-vl` |
| [qwen3.5](https://ollama.com/library/qwen3.5) | Модель для визуального ввода: линейка Alibaba Qwen | картинки, инструменты, рассуждение, 0.8B, 2B, 4B, 9B, 27B, 35B, 122B | ⚪ проверить тег | `ollama pull qwen3.5` |
| [qwen3.6](https://ollama.com/library/qwen3.6) | Модель для визуального ввода: линейка Alibaba Qwen, задачи по коду, работа с агентами | картинки, инструменты, рассуждение, 27B, 35B | ⚪ проверить тег | `ollama pull qwen3.6` |
| [qwen3.8](https://ollama.com/library/qwen3.8) | Модель для визуального ввода: линейка Alibaba Qwen, задачи по коду, работа с длинным вводом, работа с агентами | картинки, инструменты, рассуждение, 27B | 🟢 локальный тег | `ollama pull qwen3.8` |
| [qwen3.8-flash-next](https://ollama.com/library/qwen3.8-flash-next) | Модель для визуального ввода: линейка Alibaba Qwen | картинки, инструменты, рассуждение | ⚪ проверить тег | `ollama pull qwen3.8-flash-next` |
| [qwen4](https://ollama.com/library/qwen4) | Модель для визуального ввода: линейка Alibaba Qwen, задачи по коду, работа с агентами | картинки, инструменты, рассуждение | 🟢 локальный тег | `ollama pull qwen4` |

<a id="audio"></a>

## Аудио и речь

Смотри карточку: распознавание, генерация или другой аудиорежим.

| Модель | Назначение | Метки / размеры в каталоге | Стоимость | Команда или инструкция |
| --- | --- | --- | --- | --- |
| [phonon](https://ollama.com/library/phonon) | Модель для аудио или речи: диалог | смотри карточку | ⚪ проверить тег | `ollama pull phonon` |

<a id="embedding"></a>

## Эмбеддинги и поиск

Преобразование данных для поиска; обычно это не чат.

| Модель | Назначение | Метки / размеры в каталоге | Стоимость | Команда или инструкция |
| --- | --- | --- | --- | --- |
| [all-minilm](https://ollama.com/library/all-minilm) | Кодирует данные для поиска: поиск по данным | эмбеддинги, 22M, 33M | ⚪ проверить тег | `ollama pull all-minilm` |
| [bge-large](https://ollama.com/library/bge-large) | Кодирует данные для поиска: поиск по данным | эмбеддинги, 335M | ⚪ проверить тег | `ollama pull bge-large` |
| [bge-m3](https://ollama.com/library/bge-m3) | Кодирует данные для поиска | эмбеддинги, 567M | ⚪ проверить тег | `ollama pull bge-m3` |
| [embeddinggemma](https://ollama.com/library/embeddinggemma) | Кодирует данные для поиска: поиск по данным | эмбеддинги, 300M | ⚪ проверить тег | `ollama pull embeddinggemma` |
| [embeddinggemma-2](https://ollama.com/library/embeddinggemma-2) | Кодирует данные для поиска: поиск по данным | картинки, эмбеддинги, аудио, 270M, 440M, 570M, 740M | ⚪ проверить тег | `ollama pull embeddinggemma-2` |
| [embeddinggemma-biomed](https://ollama.com/library/embeddinggemma-biomed) | Кодирует данные для поиска: поиск по данным | картинки, эмбеддинги, аудио, 740M | ⚪ проверить тег | `ollama pull embeddinggemma-biomed` |
| [granite-embedding](https://ollama.com/library/granite-embedding) | Кодирует данные для поиска: семейство IBM Granite, несколько языков, поиск по данным | эмбеддинги, 30M, 278M | ⚪ проверить тег | `ollama pull granite-embedding` |
| [laya](https://ollama.com/library/laya) | Кодирует данные для поиска: адаптированная сборка | эмбеддинги, классификация | ⚪ проверить тег | `ollama pull laya` |
| [mxbai-embed-large](https://ollama.com/library/mxbai-embed-large) | Кодирует данные для поиска: поиск по данным | эмбеддинги, 335M | ⚪ проверить тег | `ollama pull mxbai-embed-large` |
| [nomic-embed-text](https://ollama.com/library/nomic-embed-text) | Преобразует текст в числа для семантического поиска: семейство Nomic, поиск по данным, работа с длинным вводом | эмбеддинги | 🟢 локальный тег | `ollama pull nomic-embed-text` |
| [nomic-embed-text-v2-moe](https://ollama.com/library/nomic-embed-text-v2-moe) | Кодирует данные для поиска: семейство Nomic, несколько языков, поиск по данным | эмбеддинги | ⚪ проверить тег | `ollama pull nomic-embed-text-v2-moe` |
| [paraphrase-multilingual](https://ollama.com/library/paraphrase-multilingual) | Кодирует данные для поиска | эмбеддинги, 278M | ⚪ проверить тег | `ollama pull paraphrase-multilingual` |
| [qwen3-embedding](https://ollama.com/library/qwen3-embedding) | Кодирует данные для поиска: линейка Alibaba Qwen, поиск по данным | эмбеддинги, 0.6B, 4B, 8B | ⚪ проверить тег | `ollama pull qwen3-embedding` |
| [snowflake-arctic-embed](https://ollama.com/library/snowflake-arctic-embed) | Кодирует данные для поиска: поиск по данным | эмбеддинги, 22M, 33M, 110M, 137M, 335M | ⚪ проверить тег | `ollama pull snowflake-arctic-embed` |
| [snowflake-arctic-embed2](https://ollama.com/library/snowflake-arctic-embed2) | Кодирует данные для поиска: несколько языков, поиск по данным | эмбеддинги, 568M | ⚪ проверить тег | `ollama pull snowflake-arctic-embed2` |

<a id="special"></a>

## Специальные и сторонние модели

Перевод, классификация, компактные варианты и модификации.

| Модель | Назначение | Метки / размеры в каталоге | Стоимость | Команда или инструкция |
| --- | --- | --- | --- | --- |
| [autotrust-jev](https://ollama.com/library/autotrust-jev) | Специализированный вариант | картинки, классификация, 9B, 35B | ⚪ проверить тег | `ollama pull autotrust-jev` |
| [clef](https://ollama.com/library/clef) | Отвечает на вопросы с заданной схемой ответа | картинки, классификация, есть облачный режим, 27B | ☁️ Cloud · тариф отдельно | `ollama pull clef` |
| [clef-flash](https://ollama.com/library/clef-flash) | Специализированный вариант | картинки, классификация, 9B | ⚪ проверить тег | `ollama pull clef-flash` |
| [d1](https://ollama.com/library/d1) | Специализированный вариант | картинки, классификация, 2B, 3B | ⚪ проверить тег | `ollama pull d1` |
| [d1-omni](https://ollama.com/library/d1-omni) | Специализированный вариант | картинки, классификация, аудио, 600M, 2B | ⚪ проверить тег | `ollama pull d1-omni` |
| [d3](https://ollama.com/library/d3) | Специализированный вариант | картинки, классификация, 2B, 4B, 9B, 27B | ⚪ проверить тег | `ollama pull d3` |
| [d3.1-nano](https://ollama.com/library/d3.1-nano) | Выбирает ответ или оценку в заданном формате | картинки, классификация, 2B | ⚪ проверить тег | `ollama pull d3.1-nano` |
| [gpt-oss-safeguard](https://ollama.com/library/gpt-oss-safeguard) | Проверяет текст на соответствие заданным правилам: семейство OpenAI gpt-oss | инструменты, рассуждение, 20B, 120B | ⚪ проверить тег | `ollama pull gpt-oss-safeguard` |
| [granite3-guardian](https://ollama.com/library/granite3-guardian) | Специализированный вариант: семейство IBM Granite | 2B, 8B | ⚪ проверить тег | `ollama pull granite3-guardian` |
| [granite4.1-guardian](https://ollama.com/library/granite4.1-guardian) | Специализированный вариант: семейство IBM Granite | инструменты, рассуждение, 8B | ⚪ проверить тег | `ollama pull granite4.1-guardian` |
| [kev](https://ollama.com/library/kev) | Специализированный вариант | классификация | ⚪ проверить тег | `ollama pull kev` |
| [llama-guard3](https://ollama.com/library/llama-guard3) | Классифицирует безопасность вводов и ответов: семейство Meta Llama, адаптированная сборка | 1B, 8B | ⚪ проверить тег | `ollama pull llama-guard3` |
| [llama2-uncensored](https://ollama.com/library/llama2-uncensored) | Специализированный вариант: семейство Meta Llama, пометка автора о снижении отказов | 7B, 70B | ⚪ проверить тег | `ollama pull llama2-uncensored` |
| [nemotron-3.5-decision](https://ollama.com/library/nemotron-3.5-decision) | Специализированный вариант: семейство NVIDIA Nemotron | классификация, 8B | ⚪ проверить тег | `ollama pull nemotron-3.5-decision` |
| [nimble](https://ollama.com/library/nimble) | Специализированный вариант | инструменты, классификация, рассуждение, 9B | ⚪ проверить тег | `ollama pull nimble` |
| [nimble-v3](https://ollama.com/library/nimble-v3) | Специализированный вариант | инструменты, классификация, рассуждение, 9B | ⚪ проверить тег | `ollama pull nimble-v3` |
| [pplx-decider](https://ollama.com/library/pplx-decider) | Специализированный вариант: адаптированная сборка | картинки, классификация, 27B | ⚪ проверить тег | `ollama pull pplx-decider` |
| [pplx-decider-flash](https://ollama.com/library/pplx-decider-flash) | Специализированный вариант | картинки, классификация, 4B | ⚪ проверить тег | `ollama pull pplx-decider-flash` |
| [strands-decider](https://ollama.com/library/strands-decider) | Специализированный вариант: работа с агентами | классификация, 2B | ⚪ проверить тег | `ollama pull strands-decider` |
| [tev1](https://ollama.com/library/tev1) | Специализированный вариант | инструменты, классификация, рассуждение, 0.8B, 4B | ⚪ проверить тег | `ollama pull tev1` |
| [translategemma](https://ollama.com/library/translategemma) | Перевод между языками: перевод | картинки, 4B, 12B, 27B | ⚪ проверить тег | `ollama pull translategemma` |
| [wizard-vicuna-uncensored](https://ollama.com/library/wizard-vicuna-uncensored) | Специализированный вариант: пометка автора о снижении отказов | 7B, 13B, 30B | ⚪ проверить тег | `ollama pull wizard-vicuna-uncensored` |
| [wizardlm-uncensored](https://ollama.com/library/wizardlm-uncensored) | Специализированный вариант: пометка автора о снижении отказов | 13B | ⚪ проверить тег | `ollama pull wizardlm-uncensored` |

<a id="cloud"></a>

## Модели с облачной меткой

Доступность локальных весов и условия запуска надо сверять в карточке.

| Модель | Назначение | Метки / размеры в каталоге | Стоимость | Команда или инструкция |
| --- | --- | --- | --- | --- |
| [beam](https://ollama.com/library/beam) | Облачный вариант по метке каталога: задачи по коду, работа с агентами | инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [clef-2](https://ollama.com/library/clef-2) | Облачный вариант по метке каталога | картинки, классификация, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [deepseek-v4-pro](https://ollama.com/library/deepseek-v4-pro) | Облачный вариант по метке каталога: семейство DeepSeek, работа с длинным вводом | инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [deepseek-v4.1-flash](https://ollama.com/library/deepseek-v4.1-flash) | Облачный вариант по метке каталога: семейство DeepSeek | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [ergo](https://ollama.com/library/ergo) | Облачный вариант по метке каталога: работа с агентами | инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [glm-5.2](https://ollama.com/library/glm-5.2) | Облачный вариант по метке каталога: семейство Z.ai GLM, работа с длинным вводом | инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [glm-5.3](https://ollama.com/library/glm-5.3) | Облачный вариант по метке каталога: семейство Z.ai GLM, задачи по коду, работа с длинным вводом, работа с агентами | инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [glm-5.3-flash](https://ollama.com/library/glm-5.3-flash) | Облачный вариант по метке каталога: семейство Z.ai GLM, задачи по коду, работа с агентами | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [glm-5.4](https://ollama.com/library/glm-5.4) | Облачный вариант по метке каталога: семейство Z.ai GLM | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [hy4](https://ollama.com/library/hy4) | Облачный вариант по метке каталога: задачи по коду | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [inkling-2-small](https://ollama.com/library/inkling-2-small) | Облачный вариант по метке каталога: задачи по коду, работа с агентами | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [kimi-k2.6](https://ollama.com/library/kimi-k2.6) | Облачный вариант по метке каталога: семейство Moonshot AI, задачи по коду, работа с длинным вводом, работа с агентами | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [kimi-k2.7-code](https://ollama.com/library/kimi-k2.7-code) | Облачный вариант по метке каталога: семейство Moonshot AI, задачи по коду, работа с длинным вводом, работа с агентами | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [kimi-k3](https://ollama.com/library/kimi-k3) | Облачный вариант по метке каталога: семейство Moonshot AI, работа с агентами | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [kimi-k3.1-pro](https://ollama.com/library/kimi-k3.1-pro) | Облачный вариант по метке каталога: семейство Moonshot AI, задачи по коду, работа с длинным вводом, работа с агентами | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [mimo-v2.6-flash](https://ollama.com/library/mimo-v2.6-flash) | Облачный вариант по метке каталога | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [mimo-v2.6-pro](https://ollama.com/library/mimo-v2.6-pro) | Облачный вариант по метке каталога | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [minimax-m3](https://ollama.com/library/minimax-m3) | Облачный вариант по метке каталога: задачи по коду, работа с длинным вводом, работа с агентами | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [minimax-m3.1-flash](https://ollama.com/library/minimax-m3.1-flash) | Облачный вариант по метке каталога: задачи по коду, работа с агентами | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [mistral-large-4](https://ollama.com/library/mistral-large-4) | Облачный вариант по метке каталога: семейство Mistral AI | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [muse-spark-open](https://ollama.com/library/muse-spark-open) | Облачный вариант по метке каталога: задачи по коду, работа с длинным вводом, работа с агентами | картинки, инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
| [nemotron-3-ultra](https://ollama.com/library/nemotron-3-ultra) | Облачный вариант по метке каталога: семейство NVIDIA Nemotron, работа с агентами | инструменты, рассуждение, есть облачный режим | ☁️ Cloud · тариф отдельно | Скопируй команду из карточки; проверь Cloud |
