<p align="center">
  <img src="assets/ewwogame-icon.png" width="120" height="120" alt="EwwoGame PnS logo" />
</p>

<h1 align="center">EwwoGame PnS</h1>

<p align="center">
  <b>Автономный бот и диспетчер задач для игры <i>Puzzles &amp; Survival</i> (Windows x64)</b><br/>
  Autonomous task &amp; routine bot for <b>Puzzles &amp; Survival</b> · Разработчик: <a href="https://t.me/UpDate0909">UpDate0909</a>
</p>

<p align="center">
  <a href="https://github.com/UpDate0909/ewwogame-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/UpDate0909/ewwogame-releases?label=Release&color=f59e0b" alt="Latest Release" />
  </a>
  <img src="https://img.shields.io/badge/Game-Puzzles%20%26%20Survival-f59e0b" alt="Puzzles & Survival" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20x64-0ea5e9" alt="Windows x64" />
  <img src="https://img.shields.io/badge/UI%20%26%20Triggers-RU%20%7C%20EN%20%7C%20ZH%20%7C%20JA-10b981" alt="4 Languages" />
  <img src="https://img.shields.io/badge/Safety-Zero--Diamond-10b981" alt="Zero-Diamond" />
</p>

<p align="center">
  <a href="#-русский">Русский</a> ·
  <a href="#-english">English</a> ·
  <a href="#-中文">中文</a> ·
  <a href="#-日本語">日本語</a> ·
  <a href="https://ewwonet.ewwo.workers.dev/ewwogame/">Официальная страница</a> ·
  <a href="https://github.com/UpDate0909/ewwogame-releases/releases/latest">Скачать .exe</a> ·
  <a href="https://t.me/UpDate0909">Telegram @UpDate0909</a>
</p>

---

> **Важно:** Этот репозиторий предназначен **только для публикации готовых сборок (`.exe` + `SHA256SUMS.txt`)**. Исходный код программы, локальные шаблоны и личные данные пользователей здесь **не публикуются**.

## 🇷🇺 Русский

**EwwoGame PnS** — это портативная настольная программа от **UpDate0909** для автоматизации ежедневной рутины в игре **Puzzles & Survival** (Windows-клиент). Бот использует компьютерное зрение (шаблоны OpenCV, OmniParser ONNX, WinOCR и RapidOCR) вместо слепых кликеров, бережёт алмазы и хранит все настройки и профили строго в локальной папке `data/` рядом с `.exe`.

### Скриншоты интерфейса

<p align="center">
  <img src="assets/preview-ru.png" width="49%" alt="Интерфейс EwwoGame PnS на русском" />
  <img src="assets/preview-en.png" width="49%" alt="EwwoGame PnS English UI" />
</p>
<p align="center">
  <img src="assets/preview-dailies-en.png" width="76%" alt="Вкладка суточных квестов EwwoGame PnS" />
</p>
<p align="center"><sub>На демонстрационных скриншотах имена профилей, адреса почты и строки журнала заменены тестовыми данными.</sub></p>

### Все 14 модулей — что умеет бот в Puzzles & Survival

| № | Модуль | Что выполняет в игре |
|:-:|---|---|
| 01 | **Улучшение зданий** | Автоприоритет: ресурсные → остальные → Штаб-Квартира до заданного уровня, бесплатное завершение (`< 5 мин`) и переход по зависимостям «Перейти». |
| 02 | **Обучение войск** | Бойцы, Наездники, Стрелки, Транспорт — сбор готовых юнитов и постановка в очередь, опциональное использование ускорений. |
| 03 | **Стена и Защита** | Ремонт Стены убежища, перезапуск производства на Фабрике ловушек, проверка Щита перемирия. |
| 04 | **Альянс** | Помощь союзникам, пожертвования в технологии (`10/10`), открытие всех подарков альянса → «Удалить всё», магазин альянса и похвала за рейтинг мощи. |
| 05 | **Войска и Атаки** | Присоединение и организация сборов на **Логово Зомби** (не путая с обычными зомби). **Арена / Дуэль Героев**: 3 боя подряд с выбором 5 сильнейших героев. |
| 06 | **Отряды и Марши** | Авто-ротация отрядов на добычу ресурсов с проверкой списка невыполненных квестов (не дублирует уже добываемый ресурс до закрытия задачи). |
| 07 | **Торговый пост** | Перевозка ресурсов указанному игроку без ограничения в 10 отправок — пока остаток для отправки не достигнет нуля. |
| 08 | **Квесты (до 160 Пкт)** | Временный кэш выполненных/невыполненных заданий, автонажатие «Получить», открытие 5 сундуков активности, учёт капа уровней героев по звёздам, улучшение модулей, чипов и снаряжения. |
| 09 | **Дополнительный сбор** | Зелёные сундуки разработчиков, Центр подарков («Подарок за вход» и «План снабжения»), бесплатный VIP-сундук, Почта, сундуки в Руинах, Ноева Таверна, **Нанооружие** (производство материалов каждые 6 ч), **Радио-викторина** с общей базой правильных ответов и Загадочный торговец. |
| 10 | **Центр исследований** | Улучшение технологий в свободной очереди и быстрое исследование **Биомодификатора** напрямую через Исследовательскую лабораторию. |
| 11 | **Лазарет / Госпиталь** | Обычное лечение раненых + быстрый **чат-триггер лечения** по `N` юнитов (минимум `≥ 3 сек` времени лечения, чтобы всегда успевать нажать «Помощь»). Защита от случайного массового лечения: проверка кнопок «Очистить» и «Выбрать всё». |
| 12 | **Банк, Яма и Бусты 24ч** | Центральный банк (сбор и открытие вклада), 24-часовые усиления убежища и **Редкоземельная Шахта (Яма)** с выбором уровня. |
| 13 | **Зациклить 24/7** | Непрерывный цикл по выбранным аккаунтам (мультиаккаунт с привязкой профилей к почте): после набора `≥ 160 Пкт` бот организует походы/фарм/перевозку и переключается на следующий аккаунт. |
| 14 | **Анти-детект, ИИ и обновления** | Траектории мыши по кривым Безье, микротремор, адаптивные ожидания, защита **Zero-Diamond**, OmniParser ONNX + WinOCR + RapidOCR, **4 языка** (`RU / EN / ZH / JA`) и встроенное автообновление. |

### Чат-триггер лечения (строго по выбранному языку UI)

Бот отслеживает игровой чат **только на языке, который сейчас выбран в интерфейсе программы** — команды на других языках игнорируются:

| Язык интерфейса | Команда в чате (`N = 1–100`) | Движок OCR |
|---|---|---|
| **Русский (RU)** | `Ручки N` | WinOCR `ru-RU` |
| **English (EN)** | `Hands N`, `Help N`, `Helps N` | WinOCR `en-US` |
| **中文 (ZH)** | `帮手 N`, `求帮 N`, `帮助 N`, `互助 N` | RapidOCR `ch_PP-OCRv3` |
| **日本語 (JA)** | `握手 N`, `援助 N`, `ヘルプ N`, `手助け N` | RapidOCR CJK / WinOCR `ja-JP` |

> **Примечание для JA:** На Windows без установленного языкового пакета `ja-JP` распознавание надёжно работает по иероглифам `握手 N` и `援助 N`; катакана `ヘルプ N` распознаётся при установленном пакете `ja-JP`.

### Быстрый старт

1. Скачайте актуальный `EwwoGame_v*.exe` из раздела [**Releases**](https://github.com/UpDate0909/ewwogame-releases/releases/latest) или с сайта [**ewwonet.ewwo.workers.dev/ewwogame/**](https://ewwonet.ewwo.workers.dev/ewwogame/).
2. Поместите файл в отдельную папку (например, `C:\EwwoGame\`) и запустите. Рядом автоматически создастся локальная папка `data/` для профилей, настроек и логов.
3. Выберите язык (`RU / EN / ZH / JA`) флагом в шапке, привяжите профили к аккаунтам игры, отметьте нужные модули (оставив использование алмазов выключенным) и нажмите **«Запустить все отмеченные»** (`Ctrl + ↑`).

### Безопасность и проверка SHA-256

- **Локальные данные в безопасности:** при автообновлении бот скачивает новый `.exe`, проверяет PE-заголовок (`MZ`) и `SHA-256`, заменяет только исполняемый файл и **полностью сохраняет папку `data/`**.
- **Проверка контрольной суммы вручную (Windows):**
  ```powershell
  Get-FileHash .\EwwoGame_v0.10.64.exe -Algorithm SHA256
  ```
  или:
  ```cmd
  certutil -hashfile EwwoGame_v0.10.64.exe SHA256
  ```
  Сравните результат с файлом `SHA256SUMS.txt` из соответствующего релиза.

---

## 🇬🇧 English

**EwwoGame PnS** is a portable Windows x64 autonomous bot by **UpDate0909** designed specifically for **Puzzles & Survival**. It runs on computer vision (OpenCV templates, OmniParser ONNX, WinOCR & RapidOCR) with **Zero-Diamond protection**, Bezier mouse arcs, and strict local storage inside `data/`.

- **14 real modules:** Building Upgrades (auto-priority to HQ cap, `<5m` free finish), Troop Training, Wall & Trap Factory & Shield, Alliance (help, `10/10` tech donate, open all gifts → Delete All, shop, might like), Zombie Lair Rallies & Hero Duel (`3/3` battles with top-5 heroes), Smart Resource Gathering Rotation, Unlimited Trading Post Transfers, Daily Quests (`160 Pts`, 5 chests, cached quest state, hero star caps, modules/chips/gear), Extra Rewards (dev green chests, Gift Center, VIP, Mail, Ruins chests, Tavern, Nanoweapon 6h materials, Radio Quiz with shared answer DB, Mystery Shop), Research & Biomodifier, Hospital + strict per-language chat heal trigger (`Clear` vs `Select All` safety), Central Bank / Rare Earth Pit / 24h Boosts, 24/7 multi-account looping, and Anti-Detect + PE/`SHA-256` auto-updater.
- **Languages:** Full UI, action logs, and strict per-language chat heal triggers for **RU / EN / ZH / JA** (`EN`: `Hands N` / `Help N` / `Helps N`).
- **Release-only repository:** No private source code or user profiles are stored here. Download from [**Releases**](https://github.com/UpDate0909/ewwogame-releases/releases/latest) or [**EwwoGame Landing Page**](https://ewwonet.ewwo.workers.dev/ewwogame/).

---

## 🇨🇳 中文

**EwwoGame PnS** 是由 **UpDate0909** 开发的 **Puzzles & Survival（末日喧嚣）** Windows x64 便携版自动化机器人，基于 OpenCV 模板、OmniParser ONNX、WinOCR 与 RapidOCR 视觉识别，内置**零钻石保护**与本地 `data/` 数据隔离。

- **14 大核心模块：** 建筑升级（资源→其他→指挥中心、5分钟免费秒完）、士兵训练、城墙/陷阱工厂/护盾、联盟（帮助、科技捐献 10/10、领全部礼物后全部删除、商店与点赞）、丧尸巢穴集结与竞技场 3 场（前5战力英雄）、任务联动智能采集、贸易站无限制运输、160 活跃日常任务与 5 个宝箱、额外奖励（绿宝箱、礼物中心、VIP、邮件、废墟宝箱、酒馆、纳米武器 6 小时材料、电台共享题库、神秘商店）、科研与生物修饰、医院与严格语言匹配的聊天治疗触发（`帮手 N` / `求帮 N` / `帮助 N` / `互助 N`）、银行/稀土矿/24h增益、24/7 多账号巡回、防检测与 PE/`SHA-256` 自动更新。

---

## 🇯🇵 日本語

**EwwoGame PnS** は **UpDate0909** による **Puzzles & Survival（パズル＆サバイバル）** 専用 Windows x64 ポータブル自動化ボットです。OpenCV / OmniParser ONNX / WinOCR / RapidOCR を用い、**ダイヤ0誤消費保護**とローカル `data/` 保存に対応しています。

- **全 14 モジュール搭載：** 建物強化、兵士訓練、城壁・トラップ・シールド、ギルド（援助・技術寄付10/10・ギフト全開封→全削除・ショップ・いいね）、ゾンビの巣集結＆決闘3戦（上位5英雄）、日課連動採集、交易無制限輸送、日課 160Pt＆宝箱5個、追加報酬（緑宝箱・ギフトセンター・VIP・メール・遺跡・酒場・ナノ武器6h素材・ラジオクイズ共有DB・ミステリーショップ）、研究＆バイオモディファイヤー、病院＋言語別厳格チャット治療トリガー（`握手 N` / `援助 N` — `ja-JP` OCR導入時は `ヘルプ N` も対応）、銀行・レアアース鉱・24hブースト、24/7 複数アカウント巡回、検知対策＆PE/`SHA-256` 自動更新。

---

<p align="center">
  <b>Разработчик / Developer:</b> <a href="https://t.me/UpDate0909">UpDate0909</a> ·
  <b>Telegram:</b> <a href="https://t.me/UpDate0909">https://t.me/UpDate0909</a> ·
  <b>Website:</b> <a href="https://ewwonet.ewwo.workers.dev/ewwogame/">https://ewwonet.ewwo.workers.dev/ewwogame/</a>
</p>
