<p align="center">
  <a href="https://tentekposter.ru?utm_source=github&utm_medium=referral&utm_campaign=tentek-poster-releases"><img src="assets/marquee.jpg" alt="Tentek Poster — MCP-сервер для Claude, который публикует ваши статьи" width="100%"></a>
</p>

<h1 align="center">Tentek Poster · MCP для Claude и Codex</h1>

<p align="center">
  <b>Готовьте черновики и публикуйте статьи на vc.ru, Хабре, Дзене и ещё пяти площадках прямо из чата.</b><br>
  Без паролей и API-ключей: публикует через ваш браузер, где вы уже вошли.
</p>

<p align="center">
  <a href="https://tentekposter.ru?utm_source=github&utm_medium=referral&utm_campaign=tentek-poster-releases"><b>Сайт</b></a> ·
  <a href="https://chromewebstore.google.com/detail/ligofcljddclhdbjjnifknimjlmihhhm?utm_source=github&utm_medium=referral&utm_campaign=tentek-poster-releases"><b>Установить в Chrome</b></a> ·
  <a href="https://github.com/kaicex/tentek-poster-releases/releases/latest/download/tentek-poster.mcpb"><b>Скачать для Claude Desktop</b></a> ·
  <a href="https://www.npmjs.com/package/tentek-poster">npm</a> ·
  <a href="https://t.me/kaicex">Поддержка в Telegram</a>
</p>

<p align="center">
  <a href="https://github.com/kaicex/tentek-poster-releases/releases/latest"><img src="https://img.shields.io/github/v/release/kaicex/tentek-poster-releases?label=%D0%B2%D0%B5%D1%80%D1%81%D0%B8%D1%8F&color=ff1f9d" alt="Последняя версия"></a>
  <a href="https://www.npmjs.com/package/tentek-poster"><img src="https://img.shields.io/npm/v/tentek-poster?label=npm&color=e00e88" alt="npm"></a>
  <img src="https://img.shields.io/badge/MCP-Claude%20Desktop%20%C2%B7%20Claude%20Code-6b0842" alt="Claude Desktop и Claude Code">
</p>

---

## Skills for Claude Code & Codex

[Install skills and MCP together / Установить навыки вместе с MCP](https://github.com/kaicex/tentek-plugins/tree/main/plugins/tentek-publisher) · Claude Code & Codex. Choose this plugin or the standalone skills below to avoid duplicate setup.

[Подключите расширение и MCP / Set up the extension and MCP](https://tentekposter.ru?utm_source=github&utm_medium=skills&utm_campaign=tentek-poster-releases).
Скопируйте папку выбранного навыка целиком в `.claude/skills/` (Claude Code) или `.agents/skills/` (Codex) в корне проекта. Откройте новую сессию в проекте. Навык задаёт порядок действий, данные и инструменты предоставляет MCP.

Copy the selected folder into [Claude Code](https://code.claude.com/docs/en/skills) (`.claude/skills/`) or [Codex](https://developers.openai.com/codex/skills/) (`.agents/skills/`) in your project. Start a new session with the MCP connected.

- [Кросспостинг статей](skills/poster-crosspost/SKILL.md) · `/poster-crosspost` / `$poster-crosspost` — Подготовь версии моего кейса для vc.ru и Дзена, покажи обе в чате.
- [Черновик статьи](skills/poster-article/SKILL.md) · `/poster-article` / `$poster-article` — Собери из заметок статью для vc.ru и выдели вопросы, которые нужно уточнить до сохранения.
- [Адаптация лонгрида](skills/poster-repurpose/SKILL.md) · `/poster-repurpose` / `$poster-repurpose` — Сделай из статьи короткий пост для Сетки. Оставь один пример и ссылку на оригинал.
<!-- skills-end -->

## Попробуйте на одной статье

> Подготовь из этого текста черновик для vc.ru. Сохрани подзаголовки, добавь обложку и дай ссылку на проверку. Не публикуй.

Проверьте результат в редакторе площадки. Затем попросите адаптировать вступление для Дзена или заменить обложку в первом черновике.

<p align="center">
  <img src="assets/slide-1.jpg" alt="Пишете в Claude — публикуется везде" width="49%">
  <img src="assets/slide-2.jpg" alt="Опубликуй эту статью на vc.ru и Хабре" width="49%">
</p>

## Площадки

**vc.ru** · **DTF** · **Дзен** · **Пикабу** · **TenChat** · **Сетка** · **Хабр** · **Teletype**

<p align="center">
  <img src="assets/slide-4.jpg" alt="Один текст — на все площадки" width="49%">
  <img src="assets/slide-3.jpg" alt="Без паролей и API-ключей" width="49%">
</p>

## Как это работает

```
Claude
  │  MCP
  ▼
сервер Tentek Poster — на вашем компьютере
  │
  ▼
расширение в вашем браузере
  │
  ▼
vc.ru, Хабр, Дзен и другие площадки
```

- **Сервер** работает локально и даёт Claude инструменты: создать черновик, поправить, опубликовать, удалить.
- **Расширение** для Chrome и Яндекс Браузера отправляет запросы из вашего браузера, где вы уже вошли на сайты.
  Пароли, cookie и токены никуда не передаются.
- **Вы управляете**: публикация идёт только по вашей команде, любую площадку можно выключить в окне расширения.

## Установка

**1. Подключите MCP-сервер к своему клиенту**

- **Claude Desktop** — скачайте [tentek-poster.mcpb](https://github.com/kaicex/tentek-poster-releases/releases/latest/download/tentek-poster.mcpb)
  и откройте файл двойным кликом. Claude Desktop установит сервер сам.
- **Claude Code** — выполните в терминале:

  ```bash
  claude mcp add --scope user tentek-poster -- npx -y tentek-poster
  ```

  и перезапустите Claude Code.

- **Codex CLI** — выполните в терминале и откройте новую сессию.

  ```bash
  codex mcp add tentek-poster -- npx -y tentek-poster
  ```

**2. Установите [расширение Tentek Poster](https://chromewebstore.google.com/detail/ligofcljddclhdbjjnifknimjlmihhhm?utm_source=github&utm_medium=referral&utm_campaign=tentek-poster-releases)** в Chrome или Яндекс Браузер и войдите на площадки, где хотите публиковать.
В окне расширения у каждой площадки виден ваш аккаунт.

**3. Проверьте подключение.** Попросите показать доступные площадки. Бесплатно можно выбрать две, в PRO доступны все восемь.

Подробная инструкция — на [tentekposter.ru](https://tentekposter.ru?utm_source=github&utm_medium=referral&utm_campaign=tentek-poster-releases).

<p align="center">
  <img src="assets/slide-5.jpg" alt="Готово. Опубликовано везде" width="70%">
</p>

## Частые вопросы

**Нужен ли пароль или API-ключ?**
Нет. Запросы идут из вашего браузера, где вы уже вошли на площадку.

**Опубликует ли Claude что-то без меня?**
Нет. Только по вашей команде. Площадку можно выключить — тогда Claude её не видит.

**Куда уходят мои тексты?**
Напрямую на сами площадки. Сервер работает на вашем компьютере.

**Это работает только с Claude?**
Можно подключить и Codex CLI. Команда есть в разделе установки.

## Об этом репозитории

Здесь лежат готовые файлы для установки (`.mcpb` для Claude Desktop). История версий — во вкладке
[Releases](https://github.com/kaicex/tentek-poster-releases/releases).

---

<sub>Tentek Poster — независимый проект. Он не связан с vc.ru, DTF, Дзеном, Пикабу, TenChat, Сеткой, Хабром, Teletype
и Anthropic и не является их официальным продуктом. Публикует только в ваши собственные аккаунты и только по вашей команде.</sub>

<details>
<summary>English</summary>

**Tentek Poster** is an MCP server for Claude and Codex that publishes your articles to Russian-language platforms —
vc.ru, DTF, Dzen, Pikabu, TenChat, Setka, Habr and Teletype — straight from your chat.
It works through your own browser session via a Chrome extension: no passwords or API keys.

Install the [browser extension](https://chromewebstore.google.com/detail/ligofcljddclhdbjjnifknimjlmihhhm?utm_source=github&utm_medium=referral&utm_campaign=tentek-poster-releases) and sign in to your publishing platforms. Two platforms are included for free.

Install for Claude Desktop: download [tentek-poster.mcpb](https://github.com/kaicex/tentek-poster-releases/releases/latest/download/tentek-poster.mcpb) and double-click it.
For Codex CLI: `codex mcp add tentek-poster -- npx -y tentek-poster`.

For Claude Code: `claude mcp add --scope user tentek-poster -- npx -y tentek-poster`.
More at [tentekposter.ru](https://tentekposter.ru?utm_source=github&utm_medium=referral&utm_campaign=tentek-poster-releases).
</details>

---

[**Tentek**](https://github.com/kaicex/tentek-tools)  ·  [Wordstat Bridge](https://github.com/kaicex/wordstat-bridge)  ·  [Image Generator for Claude](https://github.com/kaicex/tentek-image-releases)
