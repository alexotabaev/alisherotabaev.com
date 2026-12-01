# alisherotabaev.com — личный сайт Алишера Отабаева

Статический сайт: выгрузка из Tilda (334 страницы), переложенная на GitHub Pages —
ветка `main`, корень репозитория, домен из `CNAME`. Сервера нет: что лежит в `main`,
то через 1–2 минуты после push и на сайте. Репозиторий **открытый**.
Подробности генераторов — `README.md`, дизайн-система — `DESIGN.md`.

## Что где
- Страницы Tilda разложены по человекочитаемым адресам: `about/index.html` → `/about/`.
  43 страницы без адреса остались в корне как `pageXXXXXX.html`.
- `css/`, `js/`, `images/`, `files/` — общие ресурсы; свои шрифты — `files/fonts/`.
- `404.html`, `sitemap.xml`, `robots.txt`, `llms.txt` — служебные файлы корня.
- `_tools/` — генераторы и проверки (Node 22, Python 3). Папки на `_` и `.` Jekyll не публикует.
- `.github/workflows/opensource.yml` — CI: пересобирает генерируемые разделы и краснеет,
  если результат разошёлся с закоммиченным. Публикацию не блокирует.

## Генерируемые разделы — HTML руками не править
| Раздел | Источник | Сборка |
|---|---|---|
| `/opensource/` | `_tools/opensource/data.json` | `node _tools/opensource/build.mjs` |
| `/news/` | `_tools/news/issues/*.json` | `node _tools/news/build.mjs` |
| `/razbor/` | `_tools/razbor/<slug>.md` + `data.json` | `node _tools/razbor/build.mjs` |
| гайды, услуги, шаблоны, кейсы | `_tools/{guides,services,templates,cases}/data.json` | их `build.mjs` |

- Общая обёртка новых страниц — `_tools/shared/layout.mjs`, данные сайта — `_tools/shared/site.json`.
- `_tools/hygiene/*` — правки по всем страницам Tilda: noindex, ссылки, alt, шрифты,
  навигация, аналитика, карта сайта.
- Пересобрать всё разом (карта сайта — последней): `bash _tools/build-all.sh`.

## Как править и публиковать
1. `git pull` — сайт правят разные сессии.
2. Обычная страница Tilda — правка прямо в её `index.html`.
   Генерируемая — правка источника в `_tools/…`, затем сборка.
3. Проверка: `bash _tools/build-all.sh` (в конце запускает `_tools/opensource/check.py`),
   потом `git diff` — в нём только ожидаемые изменения.
4. Посмотреть локально: `python3 -m http.server 8000` в корне → http://localhost:8000/about/.
5. Коммит по-русски, push в `main`. GitHub Pages публикует сам;
   статус сборки — `gh api repos/alexotabaev/alisherotabaev.com/pages`.
6. После публикации открыть изменённый адрес на https://alisherotabaev.com и проверить глазами.

## Чего нельзя
- Никаких паролей, ключей и личных данных в репозитории — он открытый.
  Страницы под паролем — только через `_tools/private/build.mjs` (шифрует);
  исходники лежат в `_private/`, она в `.gitignore`.
- Не править HTML генерируемых разделов — следующая сборка молча затрёт правку.
- Не возвращать Google Fonts — шрифты свои, за этим следит `check.py`.
- Любой `.md` в корне Jekyll превращает в публичную страницу (так открыт `/DESIGN`).
  Служебные файлы добавлять в `exclude` в `_config.yml` — как этот `CLAUDE.md`.

## Рядом
- **alisherotabaev.ru** — отдельный открытый репозиторий `alexotabaev/alisherotabaev.ru`
  (на Маке `~/Developer/alisherotabaev.ru`), тоже GitHub Pages. Только переадресация:
  любой путь на .ru и www.ru открывает тот же путь на https://alisherotabaev.com.
- DNS обоих доменов — в Beget (cp.beget.com → DNS); A-записи указывают на GitHub Pages
  (185.199.108–111.153). Почтовые MX и TXT там не трогать.
- Сайт не входит в четыре доски NLS — карточка на доске для правок не нужна.
- Общие правила владельца — `~/.claude/CLAUDE.md`;
  карта всех проектов — `~/Documents/Claude/Общее/карта-проектов.md`.
