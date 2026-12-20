<a id="top"></a>

<p align="center">
  <img src="assets/awesome-ai-banner.svg" width="900" alt="Awesome AI: русскоязычный каталог ИИ-инструментов KorrVyrN">
</p>

# Awesome AI

Хочешь **запустить ИИ на своём ПК**, **сделать ролик** или **найти готовый промпт**? Выбери задачу ниже. У инструментов есть ссылки на исходники, требования и короткие тесты для первого запуска.

**[🌱 Я новичок: пошаговый гид с нуля →](guides/beginner.md)**

**[Начать с практикума на 5 минут →](guides/quick-start.md)** · **[Промпт → результат](guides/prompt-examples.md)** · [Пять рабочих шаблонов](guides/work-prompts.md)

[Перейти ко всему каталогу ↓](#index) · [Как читать оценки и статусы](#checks)

> **Не нужно ставить всё подряд.** Это каталог, не список обязательных установок. Выбери одну задачу ниже, открой карточку и выполни её мини-тест. «Ещё не запускали» значит, что инструмент пока не проверяли в работе.

<a id="start"></a>

## Что хочешь сделать?

**💬 Запустить ИИ на своём ПК**  
Открой [выбор моделей для Ollama](guides/ollama-models.md): текст, картинки или код. Есть [рейтинг для старта](guides/ollama-models.md#model-ranking) и [полный индекс библиотеки](guides/ollama-library.md). Ollama запускает разные модели; Qwen — только один из вариантов.

**🎬 Собрать первый ролик**  
[VoiceStudio](#p1) делает озвучку. [Whisper](#p2) превращает речь в субтитры, а [FFmpeg](#p5) режет и собирает видео. Для начала открой [маршрут видеомонтажа](guides/video-production.md): титры, анимация, паузы и экспорт в MP4.

**📋 Найти готовый промпт без установки**  
Открой [99 шпаргалок](guides/prompt-library.md). Скопируй текст из рамки в поле сообщения в ChatGPT, Claude, DeepSeek или Gemini.

**🤖 Собрать помощника или поиск по документам**  
Начни с [идей и первых тестов](guides/project-ideas.md): голосовой помощник, поиск с источниками, дашборд и автоматизация.

<a id="index"></a>

## Каталог инструментов · 25 карточек

| Раздел | Что внутри |
| --- | --- |
| [Голос, видео и анимация](#audio) | Озвучка, дубляж, субтитры и монтаж · 5 |
| [Локальные модели и API](#local) | Чат на ПК, запуск моделей и выбор провайдера · 5 |
| [Агенты и автоматизация](#agents) | Помощники, интеграции и проверка навыков · 6 |
| [Разработка и поиск по документам](#dev) | Интерфейсы, API и векторный поиск · 7 |
| [Сборки моделей на Hugging Face](#models) | Сторонние сборки Qwen в формате GGUF · 2 |

Сначала открой **русскую инструкцию** или **«Установка и проверка»** под карточкой. **«Исходники»** или англоязычный GitHub нужны, чтобы изучать сам проект; для обычного запуска ищи ссылку **«Скачать»** или отдельные шаги в карточке.

<a id="checks"></a>
### Как читать отметки

- **★★★** — первый выбор для одного из сценариев выше.
- **★★☆** — полезное дополнение или специализированный инструмент.
- **★☆☆** — экспериментальная сборка для сравнения с оригиналом.

Рейтинг отражает удобство старта и роль в подборке. Статус запуска указан отдельно. Для отметки «Проверено» нужны результат теста, версия и конфигурация компьютера.

<a id="updates"></a>
### Обновления

Значки GitHub показывают дату последнего изменения кода в основной ветке проекта через Shields.io с учётом кеширования. Нажми на значок, чтобы увидеть историю. В разделе моделей ссылки ведут на историю файлов. Перед обновлением проверь описание релиза и совместимость.

---

<a id="audio"></a>
## 01　Голос, видео и анимация

Озвучка, субтитры, дубляж и монтаж.

<a id="p1"></a>
### <img src="https://github.com/debpalash.png?size=64" width="23" height="23" alt=""> [VoiceStudio](https://github.com/debpalash/VoiceStudio)

Озвучить сценарий своим голосом или сделать дубляж видео.

★★★　[Скачать](https://github.com/debpalash/VoiceStudio/releases/latest) · [![Изменения](https://img.shields.io/github/last-commit/debpalash/VoiceStudio?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/debpalash/VoiceStudio/commits) · [Релизы](https://github.com/debpalash/VoiceStudio/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Windows x64, macOS или Linux. Доступен CPU, у OmniVoice GGUF есть ускорение Vulkan.

**Стоимость**  
Локальный запуск без подписки. У моделей могут быть свои лицензии.

**Как запустить**  
Скачай установщик для своей ОС. В Windows x64 выбери файл с окончанием `win-x64.exe`. Открой OmniVoice GGUF и создай короткую озвучку.

**Как проверить**  
Сравни две версии одной фразы с датой, числом и вопросом. Проверь ударения и паузы.

</details>

<a id="p2"></a>
### <img src="https://github.com/openai.png?size=64" width="23" height="23" alt=""> [Whisper](https://github.com/openai/whisper)

Получить текст и субтитры из аудио или видео.

★★★　[Пакет](https://pypi.org/project/openai-whisper/) · [![Изменения](https://img.shields.io/github/last-commit/openai/whisper?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/openai/whisper/commits) · [Релизы](https://github.com/openai/whisper/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Python, PyTorch и FFmpeg в PATH. Для начала подойдёт CPU и модель tiny.

**Стоимость**  
Локально бесплатно.

**Как запустить**  
В отдельном окружении выполни `python -m pip install -U openai-whisper`.

**Как проверить**  
В папке с записью запусти `whisper sample.wav --language Russian --model tiny --output_format srt`. Проверь таймкоды в файле SRT.

</details>

<a id="p3"></a>
### <img src="https://github.com/snakers4.png?size=64" width="23" height="23" alt=""> [Silero Models](https://github.com/snakers4/silero-models)

Озвучивать русские фразы для ботов и голосовых уведомлений.

★★☆　[Пакет](https://pypi.org/project/silero/) · [![Изменения](https://img.shields.io/github/last-commit/snakers4/silero-models?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/snakers4/silero-models/commits) · [Релизы](https://github.com/snakers4/silero-models/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Python, PyTorch, CPU. Для первой загрузки весов нужен интернет.

**Стоимость**  
Лицензия зависит от конкретного голоса и модели.

**Как запустить**  
Установи PyTorch и `python -m pip install silero`. В README выбери пример Text-to-Speech для русского языка.

**Как проверить**  
Сохрани короткий WAV и проверь, правильно ли произнесены числа и сокращения.

</details>

<a id="p4"></a>
### <img src="https://github.com/lemomo-ai.png?size=64" width="23" height="23" alt=""> [Lemo Opuscar](https://github.com/lemomo-ai/lemo-opuscar)

Сделать анимированный ролик по сценарию с помощью кода.

★★☆　[ZIP](https://github.com/lemomo-ai/lemo-opuscar/archive/refs/heads/main.zip) · [![Изменения](https://img.shields.io/github/last-commit/lemomo-ai/lemo-opuscar?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/lemomo-ai/lemo-opuscar/commits) · [Релизы](https://github.com/lemomo-ai/lemo-opuscar/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Агент для работы с кодом, Node.js 20+, FFmpeg 7+, Python 3.11+ или uv.

**Стоимость**  
Материалы открыты. Работа агента и внешняя генерация могут расходовать платные лимиты.

**Как запустить**  
Скачай проект. Открой DIRECTOR.md и TECHNIQUE.md, затем выбери один STYLE.md.

**Как проверить**  
Собери пятисекундную заставку и проверь воспроизведение MP4 со звуком.

</details>

<a id="p5"></a>
### <img src="https://github.com/FFmpeg.png?size=64" width="23" height="23" alt=""> [FFmpeg](https://github.com/FFmpeg/FFmpeg)

Смонтировать клипы, извлечь звук или подготовить аудио для Whisper.

★★★　[Сборки](https://ffmpeg.org/download.html) · [![Изменения](https://img.shields.io/github/last-commit/FFmpeg/FFmpeg?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/FFmpeg/FFmpeg/commits) · [Релизы](https://github.com/FFmpeg/FFmpeg/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Windows, macOS или Linux. Базовые операции работают на CPU.

**Стоимость**  
Бесплатно. Условия распространения зависят от сборки.

**Как запустить**  
Выбери сборку для своей ОС на странице загрузок. Добавь каталог с исполняемым файлом в PATH и проверь `ffmpeg -version`.

**Как проверить**  
Выполни `ffmpeg -i clip.mp4 -vn -ac 1 -ar 16000 sample.wav` на своём клипе. Прослушай WAV.

</details>

[↑ К разделам](#index)　·　[К началу](#top)

---

<a id="local"></a>
## 02　Локальные модели и API

Чат на своём компьютере и подключение моделей.

<a id="p6"></a>
### <img src="https://github.com/ollama.png?size=64" width="23" height="23" alt=""> [Ollama](https://github.com/ollama/ollama)

Запустить локальный чат и подключить модель к другим приложениям. **[Выбрать модель по задаче и памяти →](guides/ollama-models.md)**

★★★　[Скачать](https://ollama.com/download) · [![Изменения](https://img.shields.io/github/last-commit/ollama/ollama?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/ollama/ollama/commits) · [Релизы](https://github.com/ollama/ollama/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Windows 10 22H2+ или другая поддерживаемая ОС. Требования к памяти зависят от модели и длины контекста.

**Стоимость**  
Локальные запросы без оплаты за токены. Облачные планы отдельно.

**Как запустить**  
Установи приложение и выполни `ollama run qwen3:1.7b`. При первом запуске загрузятся веса.

**Как проверить**  
Задай вопрос на русском. В другом терминале проверь `ollama ps` и столбец PROCESSOR.

</details>

<a id="p7"></a>
### <img src="https://github.com/QwenLM.png?size=64" width="23" height="23" alt=""> [Qwen 4](https://github.com/QwenLM/Qwen4)

Изучить семейство Qwen 4 и выбрать модель для сложных запросов.

★★☆　[Веса](https://huggingface.co/Qwen/Qwen4-35B-A3B) · [![Изменения](https://img.shields.io/github/last-commit/QwenLM/Qwen4?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/QwenLM/Qwen4/commits) · [Релизы](https://github.com/QwenLM/Qwen4/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Совместимый движок и память для весов, таблиц и контекста. Размер скачивания не равен пиковому расходу памяти.

**Стоимость**  
Доступны открытые веса. При облачном запуске действует тариф провайдера.

**Как запустить**  
Открой карточку модели, сверь требования к движку и выбери формат под свой компьютер. Для GGUF смотри также раздел 05.

**Как проверить**  
Дай модели небольшой текст и попроси вернуть три факта в JSON. Сравни с исходником.

</details>

<a id="p8"></a>

### <img src="https://github.com/QwenLM.png?size=64" width="23" height="23" alt=""> [Qwen 3](guides/qwen3-windows.md)

Модель, которая отвечает на вопросы на твоём компьютере. **Qwen3** пишет ответ, а **Ollama** её запускает.

★★★　**[🚀 Первый запуск по-русски](guides/qwen3-windows.md)** · **[Выбрать размер модели](guides/qwen3-windows.md#choose-model)** · [Скачать Ollama для Windows](https://ollama.com/download/windows) · [Модели](https://ollama.com/library/qwen3) · [Исходники на GitHub](https://github.com/QwenLM/Qwen3) · [Релизы](https://github.com/QwenLM/Qwen3/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Ollama, интернет для первой загрузки и свободное место. На странице Qwen3 на GitHub ничего скачивать не нужно.

**Стоимость**  
Локально без платы за запросы.

**Как запустить**  
На Windows установи Ollama, открой PowerShell и выполни `ollama run qwen3:1.7b`. Это команда для PowerShell, не для поля сообщения в ChatGPT.

**Как проверить**  
Когда появится поле ввода в PowerShell, задай вопрос по-русски. Появился ответ — первый тест прошёл.

</details>

<a id="p9"></a>
### <img src="https://github.com/ggml-org.png?size=64" width="23" height="23" alt=""> [llama.cpp](https://github.com/ggml-org/llama.cpp)

Запускать файлы GGUF напрямую и выбирать, какую часть модели загрузить в видеопамять.

★★☆　[Сборки](https://github.com/ggml-org/llama.cpp/releases/latest) · [![Изменения](https://img.shields.io/github/last-commit/ggml-org/llama.cpp?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/ggml-org/llama.cpp/commits) · [Релизы](https://github.com/ggml-org/llama.cpp/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Сборка под ОС и процессор. Для ускорения на совместимых Radeon выбери Vulkan.

**Стоимость**  
Движок бесплатный. Лицензия весов проверяется отдельно.

**Как запустить**  
Распакуй сборку с релизами. Из папки с программой в Windows запусти `.\llama-cli.exe --version`.

**Как проверить**  
Для однофайловой модели выполни `.\llama-cli.exe -m model.gguf -c 2048 -p "Привет"` с реальным именем файла.

</details>

<a id="p10"></a>
### <img src="https://github.com/tashfeenahmed.png?size=64" width="23" height="23" alt=""> [FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi)

Подключить несколько поставщиков моделей к одному API и переключаться между ними.

★★☆　[Microsoft Store](https://apps.microsoft.com/detail/9PBN6G8K2B7F) · [![Изменения](https://img.shields.io/github/last-commit/tashfeenahmed/freellmapi?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/tashfeenahmed/freellmapi/commits) · [Релизы](https://github.com/tashfeenahmed/freellmapi/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Приложение Windows или Docker, доступ к выбранным провайдерам.

**Стоимость**  
Локальный шлюз доступен бесплатно. Квоты, платные модели и обновления каталога зависят от тарифа.

**Как запустить**  
В Windows установи приложение. В Keys добавь ключ одного провайдера. Проверь, какие модели доступны бесплатно.

**Как проверить**  
Отправь тестовое сообщение через Playground и проверь название провайдера. Не публикуй ключи.

</details>

[↑ К разделам](#index)　·　[К началу](#top)

---

<a id="agents"></a>
## 03　Агенты и автоматизация

Помощники, интеграции и проверка навыков.

<a id="p11"></a>
### <img src="https://github.com/NousResearch.png?size=64" width="23" height="23" alt=""> [Hermes Agent](https://github.com/NousResearch/hermes-agent)

Собрать персонального помощника с памятью и инструментами.

★★★　[Скачать](https://hermesagent.com/desktop#downloads) · [![Изменения](https://img.shields.io/github/last-commit/NousResearch/hermes-agent?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/NousResearch/hermes-agent/commits) · [Релизы](https://github.com/NousResearch/hermes-agent/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Windows, macOS или Linux и модель с надёжным вызовом инструментов.

**Стоимость**  
Агент открыт. Расходы зависят от выбранной модели и сервисов.

**Как запустить**  
Установи Hermes Desktop, укажи провайдера или локальный сервер Ollama. Для начала выдели отдельную папку с тестовыми файлами.

**Как проверить**  
Попроси посчитать файлы в папке и сравни ответ с проводником. Проверь запросы на разрешение действий.

</details>

<a id="p12"></a>
### <img src="https://github.com/Panniantong.png?size=64" width="23" height="23" alt=""> [Agent Reach](https://github.com/Panniantong/Agent-Reach)

Дать агенту инструменты чтения открытых страниц и поиска по платформам.

★★☆　[Инструкция](https://github.com/Panniantong/Agent-Reach/blob/main/docs/install.md) · [![Изменения](https://img.shields.io/github/last-commit/Panniantong/Agent-Reach?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/Panniantong/Agent-Reach/commits) · [Релизы](https://github.com/Panniantong/Agent-Reach/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Python и зависимости выбранных источников. Часть источников требует авторизации.

**Стоимость**  
Код открыт. Внешние сервисы могут брать плату.

**Как запустить**  
Следуй инструкции из GitHub по ссылке. Одноимённый пакет agent-reach на PyPI относится к другому проекту.

**Как проверить**  
Запусти `agent-reach doctor` и проверь один публичный URL без передачи данных аккаунта.

</details>

<a id="p13"></a>
### <img src="https://github.com/n8n-io.png?size=64" width="23" height="23" alt=""> [n8n](https://github.com/n8n-io/n8n)

Связать API, ботов и обработку данных в визуальном редакторе.

★★★　[Инструкция](https://docs.n8n.io/hosting/installation/npm/) · [![Изменения](https://img.shields.io/github/last-commit/n8n-io/n8n?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/n8n-io/n8n/commits) · [Релизы](https://github.com/n8n-io/n8n/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Node.js с npm или Docker. Для облачной версии нужен браузер.

**Стоимость**  
Для личного использования есть бесплатная Community Edition. Облако платное.

**Как запустить**  
Для локального теста выполни `npx n8n` и открой `http://localhost:5678`.

**Как проверить**  
Соедини Manual Trigger и Edit Fields, добавь поле `message` и запусти вручную.

</details>

<a id="p14"></a>
### <img src="https://github.com/modelcontextprotocol.png?size=64" width="23" height="23" alt=""> [MCP Servers](https://github.com/modelcontextprotocol/servers)

Подключить к ИИ инструменты через протокол MCP.

★★☆　[Пример](https://github.com/modelcontextprotocol/servers/tree/main/src/filesystem) · [![Изменения](https://img.shields.io/github/last-commit/modelcontextprotocol/servers?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/modelcontextprotocol/servers/commits) · [Релизы](https://github.com/modelcontextprotocol/servers/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Совместимый клиент MCP. Для примеров нужны Node.js или Python в зависимости от сервера.

**Стоимость**  
Примеры бесплатны. У сторонних сервисов свои тарифы.

**Как запустить**  
Открой README выбранного сервера. Для Filesystem укажи в конфигурации клиента только отдельную тестовую папку.

**Как проверить**  
Сверь список файлов в этой папке с ответом агента.

</details>

<a id="p15"></a>
### <img src="https://github.com/langchain-ai.png?size=64" width="23" height="23" alt=""> [LangGraph](https://github.com/langchain-ai/langgraph)

Описать последовательность действий агента с ветвлением и повторными попытками.

★★☆　[Пакет](https://pypi.org/project/langgraph/) · [![Изменения](https://img.shields.io/github/last-commit/langchain-ai/langgraph?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/langchain-ai/langgraph/commits) · [Релизы](https://github.com/langchain-ai/langgraph/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Python в отдельном виртуальном окружении.

**Стоимость**  
Библиотека бесплатна. Модели и размещение могут оплачиваться отдельно.

**Как запустить**  
Выполни `python -m pip install -U langgraph`. Начни с двух функций без внешних API.

**Как проверить**  
Проверь `python -c "from langgraph.graph import StateGraph"` и собери граф с двумя вариантами выхода.

</details>

<a id="p16"></a>
### <img src="https://github.com/NVIDIA.png?size=64" width="23" height="23" alt=""> [NVIDIA SkillSpector](https://github.com/NVIDIA/SkillSpector)

Проверить файлы навыка агента перед подключением.

★★☆　[Пакет](https://pypi.org/project/skillspector/) · [![Изменения](https://img.shields.io/github/last-commit/NVIDIA/SkillSpector?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/NVIDIA/SkillSpector/commits) · [Релизы](https://github.com/NVIDIA/SkillSpector/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Для установки через uv подойдёт Python 3.13.

**Стоимость**  
Доступна локальная проверка. Внешние модели могут потребовать ключи.

**Как запустить**  
После установки uv выполни `uv tool install --python 3.13 skillspector`.

**Как проверить**  
Проверь `skillspector --help`, затем изучи отчёт по одной папке с навыком. Даже чистый отчёт не гарантирует безопасность.

</details>

[↑ К разделам](#index)　·　[К началу](#top)

---

<a id="dev"></a>
## 04　Разработка и поиск по документам

Код, интерфейсы, API и векторный поиск.

<a id="p17"></a>
### <img src="https://github.com/openai.png?size=64" width="23" height="23" alt=""> [Codex](https://github.com/openai/codex)

Разобраться в чужом коде, найти ошибку и подготовить тесты.

★★☆　[Сборки](https://github.com/openai/codex/releases/latest) · [![Изменения](https://img.shields.io/github/last-commit/openai/codex?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/openai/codex/commits) · [Релизы](https://github.com/openai/codex/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Терминал, Node.js с npm для этого способа установки и доступ к модели.

**Стоимость**  
Клиент открыт. Использование модели зависит от подписки или тарифа API.

**Как запустить**  
Выполни `npm install -g @openai/codex`, затем `codex` в папке учебного проекта и пройди вход.

**Как проверить**  
Попроси объяснить один файл без изменений. Проверь результат командой `git status`.

</details>

<a id="p18"></a>
### <img src="https://github.com/DietrichGebert.png?size=64" width="23" height="23" alt=""> [Ponytail](https://github.com/DietrichGebert/ponytail)

Подсказать агенту, когда задачу можно решить меньшим количеством кода.

★★☆　[SKILL.md](https://github.com/DietrichGebert/ponytail/blob/main/skills/ponytail/SKILL.md) · [![Изменения](https://img.shields.io/github/last-commit/DietrichGebert/ponytail?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/DietrichGebert/ponytail/commits) · [Релизы](https://github.com/DietrichGebert/ponytail/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Поддерживаемый агент или проект с файлом инструкций.

**Стоимость**  
Инструкции открыты. Экономия токенов зависит от задачи.

**Как запустить**  
Прочитай SKILL.md и добавь навык в агент по инструкции README. Сохрани текущие правила проекта.

**Как проверить**  
Сравни две реализации одной правки по тестам, размеру изменений и расходу токенов.

</details>

<a id="p19"></a>
### <img src="https://github.com/qdrant.png?size=64" width="23" height="23" alt=""> [Qdrant](https://github.com/qdrant/qdrant)

Находить близкие по смыслу фрагменты документов для ответов со ссылками на источники.

★★★　[Инструкция](https://qdrant.tech/documentation/quickstart/) · [![Изменения](https://img.shields.io/github/last-commit/qdrant/qdrant?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/qdrant/qdrant/commits) · [Релизы](https://github.com/qdrant/qdrant/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Для небольшого теста достаточно Python. Сервер можно развернуть отдельно.

**Стоимость**  
Локальный запуск бесплатный. В облаке действуют отдельные тарифы.

**Как запустить**  
Установи `python -m pip install qdrant-client`. В Python создай `QdrantClient(":memory:")` из пакета qdrant_client.

**Как проверить**  
Добавь три тестовых вектора и проверь, что поиск по одному из них возвращает его первым. Данные в памяти пропадут после выхода.

</details>

<a id="p20"></a>
### <img src="https://github.com/fastapi.png?size=64" width="23" height="23" alt=""> [FastAPI](https://github.com/fastapi/fastapi)

Сделать HTTP API для бота или локальной модели.

★★☆　[Первый запуск](https://fastapi.tiangolo.com/tutorial/first-steps/) · [![Изменения](https://img.shields.io/github/last-commit/fastapi/fastapi?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/fastapi/fastapi/commits) · [Релизы](https://github.com/fastapi/fastapi/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Python с виртуальным окружением.

**Стоимость**  
Библиотека бесплатна. Хостинг зависит от места запуска.

**Как запустить**  
Установи `python -m pip install "fastapi[standard]"`. Сохрани первый пример из руководства в main.py и запусти `fastapi dev main.py`.

**Как проверить**  
Открой `http://127.0.0.1:8000/docs` и выполни GET-запрос.

</details>

<a id="p21"></a>
### <img src="https://github.com/microsoft.png?size=64" width="23" height="23" alt=""> [VS Code](https://github.com/microsoft/vscode)

Редактировать код и запускать команды в терминале проекта.

★★☆　[Скачать](https://code.visualstudio.com/download) · [![Изменения](https://img.shields.io/github/last-commit/microsoft/vscode?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/microsoft/vscode/commits) · [Релизы](https://github.com/microsoft/vscode/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Windows, macOS или Linux. Интерпретаторы языков устанавливаются отдельно.

**Стоимость**  
Редактор доступен бесплатно. У расширений могут быть свои тарифы.

**Как запустить**  
Выбери установщик под свою ОС. Открой папку проекта через File → Open Folder.

**Как проверить**  
Создай текстовый файл и открой встроенный терминал. Убедись, что текущий путь совпадает с папкой проекта.

</details>

<a id="p22"></a>
### <img src="https://github.com/react.png?size=64" width="23" height="23" alt=""> [React](https://github.com/react/react)

Собрать интерфейс для чата или панели управления.

★★☆　[Инструкция](https://react.dev/learn/build-a-react-app-from-scratch) · [![Изменения](https://img.shields.io/github/last-commit/react/react?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/react/react/commits) · [Релизы](https://github.com/react/react/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Node.js с npm и браузер.

**Стоимость**  
Библиотека бесплатна. Публикация зависит от хостинга.

**Как запустить**  
Для локального прототипа выполни `npm create vite@latest ai-panel -- --template react`. Перейди в ai-panel, выполни `npm install`, затем `npm run dev`.

**Как проверить**  
Открой адрес из терминала и поменяй заголовок в src/App.jsx.

</details>

<a id="p23"></a>
### <img src="https://github.com/docker.png?size=64" width="23" height="23" alt=""> [Docker Compose](https://github.com/docker/compose)

Запускать приложение и его зависимости одной командой.

★★☆　[Установка](https://docs.docker.com/compose/install/) · [![Изменения](https://img.shields.io/github/last-commit/docker/compose?label=%D0%BA%D0%BE%D0%B4&color=0F766E&style=flat-square)](https://github.com/docker/compose/commits) · [Релизы](https://github.com/docker/compose/releases)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Docker Engine с Compose или Docker Desktop. Для Windows проверь требования к виртуализации.

**Стоимость**  
Compose открыт. У Docker Desktop есть условия для коммерческого использования.

**Как запустить**  
Установи Compose по инструкции под свою ОС. В Windows он входит в Docker Desktop.

**Как проверить**  
Выполни `docker compose version`. В папке с compose.yaml проверь конфигурацию через `docker compose config --quiet`.

</details>

[↑ К разделам](#index)　·　[К началу](#top)

---

<a id="models"></a>
## 05　Сборки моделей на Hugging Face

Две сторонние модификации Qwen в формате GGUF.

<a id="p24"></a>
### <img src="https://huggingface.co/front/assets/huggingface_logo-noborder.svg" width="23" height="23" alt=""> [Heretical Qwen 3.5 9B](https://huggingface.co/mradermacher/Heretical-Qwen3.5-9B-GGUF)

Попробовать модифицированную Qwen 3.5 в локальном чате.

★☆☆　[Файлы](https://huggingface.co/mradermacher/Heretical-Qwen3.5-9B-GGUF/tree/main) · [История файлов](https://huggingface.co/mradermacher/Heretical-Qwen3.5-9B-GGUF/commits/main)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Файл Q4_K_M занимает около 5,34 ГБ. Дополнительно нужна память для контекста и движка.

**Стоимость**  
Загрузка весов доступна без подписки. Проверь условия исходной модели.

**Как запустить**  
Во вкладке Files выбери Q4_K_M. Загрузи файл в совместимом движке GGUF, например llama.cpp.

**Как проверить**  
Начни с контекста 2048 и сравни время ответа на русскоязычный запрос с базовой моделью.

</details>

<a id="p25"></a>
### <img src="https://huggingface.co/front/assets/huggingface_logo-noborder.svg" width="23" height="23" alt=""> [Qwen 4 35B A3B Heretic v3](https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF)

Сравнить модифицированную сборку Qwen 4 с исходной моделью.

★☆☆　[Файлы](https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF/tree/main) · [История файлов](https://huggingface.co/OS-Software/Qwen4-35B-A3B-Uncensored-Heretic-v3-GGUF/commits/main)

<details>
<summary>Установка и проверка · ⬜ Ещё не запускали</summary>

**Что понадобится**  
Для UD-Q4_K_XL файлы занимают 24,72 ГБ и 11,52 ГБ. Учитывай обе части и память для работы движка.

**Стоимость**  
Веса доступны без подписки. Действуют условия модели.

**Как запустить**  
Скачай обе части одной сборки в общую папку. В совместимой версии llama.cpp открой файл с окончанием `-00001-of-00002.gguf`.

**Как проверить**  
Проверь в журнале загрузку второй части. Сравни факты и формат ответа с оригиналом на одних и тех же заданиях.

</details>

[↑ К разделам](#index)　·　[К началу](#top)

