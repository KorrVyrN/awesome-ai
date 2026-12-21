# Что посмотреть, чтобы разобраться в ИИ с нуля

[← Главная](../README.md) · [Просто попробовать ИИ за 5 минут](quick-start.md)

Если тебе нужно **пользоваться** ИИ, учить Python необязательно: начни с практикума выше. Этот раздел для тех, кто хочет **писать свои программы, запускать их на Linux или понять, как проверяют модели**. Выбери одну строку, а не все сразу.

| Хочу научиться | С чего начать | Что получится |
| --- | --- | --- |
| Писать код с нуля | [Python · RU](#python) | Скрипт, который складывает время задач |
| Не теряться в терминале | [Linux · EN + шпаргалка на русском](#linux) | Создашь папку и сможешь найти её из терминала |
| Понять, как проверяют модели | [Машинное обучение · EN + пример на русском](#ml) | Разделишь примеры на обучение и проверку без кода |

[20 учебных платформ по ИИ и данным ↓](#ai-learning-platforms) · [Не про ИИ? Перейти к подборке для саморазвития ↓](#self-development)

[Фактические результаты упражнений Python и Linux](freshness.md#tested).

Для просмотра этих материалов платная подписка не нужна. У Stepik для сохранения прогресса может понадобиться аккаунт. Если английский мешает, начни с примера под видео. В YouTube на компьютере можно открыть **⚙ → Субтитры → Автоперевод → Русский**, если у ролика есть субтитры. Термины и команды проверяй по оригиналу.

<a id="python"></a>

## 1. Python: маленькая программа вместо большого курса

**Куда зайти:** [«Добрый, добрый Python», selfedu на Stepik](https://stepik.org/course/100707/promo). Открой программу курса и найди урок про числа и переменные. Если уже учишься по учебнику, используй урок как пояснение, а не как второй обязательный курс.

**Что попробовать:** в учебном редакторе курса, если он доступен для свободного запуска, или в своём Python запусти:

```python
minutes = [20, 35, 15]
print(sum(minutes))
```

`minutes` — список из трёх чисел, `sum` складывает их, `print` выводит результат. Должно получиться `70`. Замени `35` на `40`: теперь должно быть `75`. Если результат не изменился, запусти программу ещё раз после правки. Следующий шаг: [сделать маленького помощника](project-ideas.md).

<a id="linux"></a>

## 2. Linux: найди себя в терминале

**Куда зайти:** [Learn Linux TV: The Linux Command Line & Bash](https://www.learnlinux.tv/learn-the-command-line/). Найди **Finding your way around the filesystem**: это про папки и переходы между ними. Команды ниже предназначены для **терминала Linux**, в том числе Ubuntu в WSL, не для обычной командной строки Windows. Если Linux ещё нет, просто посмотри, как автор переходит между папками: для первого знакомства установка не нужна.

**Что попробовать:** в своём домашнем каталоге, если папки `awesome-ai-practice` ещё нет:

```bash
cd ~
mkdir awesome-ai-practice
cd awesome-ai-practice
pwd
```

`cd ~` возвращает домой, `mkdir` создаёт папку, следующий `cd` открывает её, а `pwd` показывает, где ты сейчас. Проверка: путь заканчивается на `/awesome-ai-practice`. Чтобы вернуться, набери `cd ~`. Права администратора не нужны.

<a id="ml"></a>

## 3. Машинное обучение: как понять, что модель не просто запомнила ответы

**Куда зайти:** [StatQuest: Cross Validation](https://www.youtube.com/watch?v=fSytzGwwBVw). Начни с **1:18**, где объясняется сама идея, и посмотри пример с **3:41**. Если пока не хочется включать английское видео, пройди упражнение ниже.

**Что попробовать без кода:** представь 12 придуманных заявок: шесть про принтер, шесть про монитор. Разложи их в три стопки, по две заявки каждого типа в каждой. Сначала учишься на первых двух стопках и проверяешь себя на третьей. Теперь меняешь проверочную стопку. Повтори, пока каждая стопка не побывает проверочной.

**Как проверить себя:** в одном раунде одна и та же заявка не может быть и в обучении, и в проверке. После трёх раундов сравни, сколько правильных ответов было в каждом. Это упражнение показывает идею перекрёстной проверки; код или настоящие рабочие заявки не нужны.


**После этого: запусти первую модель локально.** В этом игрушечном примере по числу часов с момента поступления учебной заявки модель предсказывает «сегодня» или «позже». Это выдуманные данные, не правило для работы. Нужен Python и установленный [scikit-learn](https://scikit-learn.org/stable/install.html). Открой терминал в папке, где сохранишь файл `first_ml.py`, и вставь в файл:

```python
from sklearn.tree import DecisionTreeClassifier

hours = [[1], [2], [3], [5], [6], [7]]
labels = ["позже", "позже", "позже", "сегодня", "сегодня", "сегодня"]
model = DecisionTreeClassifier(max_depth=1, random_state=0)
model.fit(hours, labels)

test_hours = [[0], [4], [8]]
expected = ["позже", "позже", "сегодня"]
answers = model.predict(test_hours).tolist()
print(answers)
print(f"Совпало: {sum(a == b for a, b in zip(answers, expected))}/{len(expected)}")
```

Запусти `python first_ml.py` (в Linux при необходимости `python3 first_ml.py`). `fit` учит модель на шести строках, `predict` проверяет её на трёх новых. Ожидается `['позже', 'позже', 'сегодня']` и `Совпало: 3/3`. Так вышло в реальном тесте на Debian 13, Python 3.12.16 и scikit-learn 1.8.0. Три удачных ответа на выдуманных числах не измеряют качество модели на реальных данных.

<a id="ai-learning-platforms"></a>

## Дополнительно: 20 платформ для обучения ИИ и данным

Это не учебный план из двадцати пунктов. **Для первого занятия** выбери Kaggle Learn, если хочешь практиковать Python и данные, либо Google AI или OpenAI Academy, если хочешь научиться пользоваться ИИ без кода. Когда освоишь Python, попробуй Harvard CS50 AI или fast.ai. Облачные платформы бери только при конкретной задаче.

Основные материалы преимущественно на английском. Если хочется начать на русском, открой [«Что такое искусственный интеллект» в Microsoft Learn](https://learn.microsoft.com/ru-ru/training/modules/what-is-artificial-intelligence/). Это вводный модуль, а не утверждение, что вся платформа переведена. Отдельные сайты предлагают перевод, но доступность русского, лабораторий и сертификатов отличается. Бесплатный вводный урок не означает бесплатность всего курса, облачных ресурсов или экзамена.

<details>
<summary><strong>🤖 Курсы от разработчиков моделей и ИИ-инструментов · 6</strong></summary>

| Платформа | Для чего открывать |
| --- | --- |
| [Anthropic](https://academy.claude.com/courses/claude-101) | Курсы по Claude и работе с ИИ |
| [OpenAI Academy](https://academy.openai.com/) | Уроки по использованию ИИ и ChatGPT |
| [Google AI](https://grow.google/ai/) | Практика ИИ для повседневных задач |
| [Meta AI](https://dev.meta.ai/) | Документация семейства Llama; это не полный курс с нуля |
| [NVIDIA](https://www.nvidia.com/en-us/training/) | Практические курсы по GPU, глубокому обучению и ИИ |
| [Hugging Face](https://huggingface.co/learn) | Учебные курсы по моделям и библиотекам |

</details>

<details>
<summary><strong>🧪 Университеты и практикумы · 6</strong></summary>

| Платформа | Для чего открывать |
| --- | --- |
| [DeepLearning.AI](https://www.deeplearning.ai/courses) | Курсы от базовых понятий до практики с LLM |
| [Stanford Online](https://online.stanford.edu/artificial-intelligence) | Университетские курсы по ИИ |
| [MIT OpenCourseWare](https://ocw.mit.edu/) | Открытые материалы MIT; ищи Machine Learning или Artificial Intelligence |
| [Harvard CS50 AI](https://cs50.harvard.edu/ai/) | Курс ИИ с проектами на Python; после базы программирования |
| [fast.ai](https://course.fast.ai/) | Глубокое обучение через практические проекты |
| [Kaggle Learn](https://www.kaggle.com/learn) | Короткие уроки по Python, pandas, SQL и ML |

</details>

<details>
<summary><strong>☁️ Курсы облачных платформ · 4</strong></summary>

| Платформа | Для чего открывать |
| --- | --- |
| [Google Cloud](https://www.skills.google/paths) | Маршруты по облаку, данным и генеративному ИИ |
| [Microsoft Learn](https://learn.microsoft.com/en-us/training/browse/?terms=artificial%20intelligence) | Учебные модули по ИИ; облачные лаборатории проверяй отдельно |
| [IBM SkillsBuild](https://skillsbuild.org/) | Вводные навыки ИИ и данных |
| [AWS AI](https://aws.amazon.com/training/learn-about/ai/) | ИИ и ML в экосистеме AWS |

</details>

<details>
<summary><strong>🗃️ Инженерия данных и базы · 4</strong></summary>

| Платформа | Для чего открывать |
| --- | --- |
| [MongoDB AI Academy](https://learn.mongodb.com/) | Курсы по MongoDB и приложениям с ИИ |
| [Databricks Academy](https://www.databricks.com/learn/training/home) | Платформа данных, аналитика и ML |
| [Snowflake University](https://learn.snowflake.com/en/) | Обучение работе с платформой данных |
| [Redis University](https://www.redis.io/learn/university) | Курсы по Redis и работе с данными |

</details>

Ссылки на платформы сверены 22.12.2026. Лаборатории, регистрацию и наличие мест не тестировал. Для поиска курса используй название темы, а не случайный сокращённый URL.

<a id="self-development"></a>

## Дополнительно: 25 ресурсов для саморазвития

Это полка по интересам, а не обязательная программа. **RU** — на русском, **EN** — на английском. Выбери одну тему, посмотри один урок и попробуй повторить что-нибудь своими руками. Ссылки ведут на каналы, конкретные открытые уроки или страницы автора.

<details>
<summary><strong>💻 Программирование, ИИ и данные · 9 ресурсов</strong></summary>

| Тема | Смотреть | Язык | С чего начать |
| --- | --- | --- | --- |
| Программирование | [freeCodeCamp](https://www.youtube.com/@freecodecamp) | EN | Напиши одну маленькую программу, прежде чем открывать длинный курс. |
| Python | [selfedu](https://www.youtube.com/@selfedu_rus) | RU | Числа и переменные. [Короткая практика](#python). |
| Веб-разработка | [Владилен Минин](https://www.youtube.com/@VladilenMinin) | RU | HTML, CSS и JavaScript: сделай страницу с одной кнопкой. |
| Java | [Telusko · вводный урок](https://www.youtube.com/watch?v=BGTx91t8q50) | EN | Выведи строку и поменяй текст; Java и JavaScript — разные языки. |
| C/C++ | [#SimpleCode](https://www.youtube.com/channel/UCtLKO1Cb2GVNrbU7Fi0pM0w) | RU | Начни с переменных и вывода текста на C++. |
| ИИ и ML | [Krish Naik](https://www.youtube.com/@krishnaik06) | EN | Пройди один пример про обучение и проверку модели. |
| Data Science | [StatQuest](https://www.youtube.com/@statquest) | EN | [Упражнение про перекрёстную проверку](#ml). |
| SQL | [Клондайк Аналитика · вводный курс](https://www.youtube.com/watch?v=FODz05lDHY0) | RU | Возьми учебную таблицу и выбери строки через `SELECT` и `WHERE`. |
| Power BI | [Алексей Колоколов](https://www.youtube.com/channel/UCs0l0u5vNKmHS3hcCHzoYsg) | RU | Собери один график из учебной таблицы и подпиши единицы. |

</details>

<details>
<summary><strong>🖥️ Linux, сети, DevOps и безопасность · 4 ресурса</strong></summary>

| Тема | Смотреть | Язык | С чего начать |
| --- | --- | --- | --- |
| Linux | [Learn Linux TV](https://www.youtube.com/@LearnLinuxTV) | EN | [Навигация по папкам в терминале](#linux). |
| Компьютерные сети | [Merion Academy](https://www.youtube.com/channel/UCSTYGpIpMIiQPspjLplB6Ow) | RU | Разберись, чем домашний адрес устройства отличается от публичного адреса. |
| DevOps | [Слёрм](https://www.youtube.com/@slurm_io) | RU | Сначала пойми, зачем нужен контейнер; Kubernetes оставь на потом. |
| Кибербезопасность | [John Hammond · беседа о защите](https://www.fbi.gov/video-repository/ahead-of-the-threat-podcast-s2-ep2.mp4/view) | EN | Послушай, почему сотрудникам не всегда нужны права администратора. |

</details>

<details>
<summary><strong>🎨 Дизайн, Excel и маркетинг · 4 ресурса</strong></summary>

| Тема | Смотреть | Язык | С чего начать |
| --- | --- | --- | --- |
| UI/UX | [Komandin](https://www.youtube.com/@komandin) | RU | Проверь, понятно ли на первом экране, куда нажать. |
| Графический дизайн | [Satori Graphics](https://www.youtube.com/@SatoriGraphics) | EN | Сделай один макет и проверь контраст заголовка с фоном. |
| Excel | [Николай Павлов · Планета Excel](https://www.youtube.com/@planetaexcel) | RU | Собери сводную таблицу из своего учебного примера. |
| Маркетинг | [HubSpot Marketing](https://www.youtube.com/channel/UCVeuau7DLrg7zlAjxxDbdww) | EN | Опиши в одном предложении, для кого твой продукт и зачем он нужен. |

</details>

<details>
<summary><strong>📈 Экономика, финансы и бизнес · 5 ресурсов</strong></summary>

| Тема | Смотреть | Язык | С чего начать |
| --- | --- | --- | --- |
| Личные финансы | [The Plain Bagel](https://www.youtube.com/@ThePlainBagel) | EN | Разбери, чем риск отличается от доходности. |
| Инвестиции | [CA Rachana Ranade](https://www.youtube.com/@CARachanaRanade) | EN, есть видео на хинди | Ищи вводные понятия; примеры часто про рынок Индии. |
| Экономика | [Marginal Revolution University](https://mru.org/) | EN | Посмотри вводный урок про спрос и предложение. |
| Стартапы | [Y Combinator](https://www.youtube.com/@ycombinator) | EN | Сформулируй проблему клиента до того, как придумывать решение. |
| Предпринимательство | [Alex Hormozi](https://www.acquisition.com/about-alex-hormozi-acquisition) | EN | Сравни два предложения для одного клиента. Видео и подкаст доступны со страницы автора. |

Инвестиционные и предпринимательские ролики здесь для изучения понятий, не для выбора ценных бумаг или обещаний заработка. Правила, налоги и доступные продукты различаются по странам.

</details>

<details>
<summary><strong>🌍 Английский, психология и история · 3 ресурса</strong></summary>

| Тема | Смотреть | Язык | С чего начать |
| --- | --- | --- | --- |
| Английский | [BBC Learning English](https://www.youtube.com/@bbclearningenglish) | EN | Один выпуск и три фразы, которые пригодятся в жизни. |
| Психология и обучение | [Sprouts](https://www.youtube.com/channel/UC-RKpEc4eE9PwJaupN91xYQ) | EN | Посмотри ролик про обучение и проверь одну идею на своём расписании. |
| История | [OverSimplified](https://www.youtube.com/channel/UCNIuvl7V8zACPpTmmNIqP2A) | EN | Воспринимай анимацию как введение в тему; даты и детали перепроверь. |

</details>
