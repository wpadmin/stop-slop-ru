# stop-slop-ru

Скилл для редактуры русской прозы в Claude Code. Помогает заметить повторы, канцелярит и случайные реплики из чата. Сохраняет факты и авторскую интонацию. По совпадениям нельзя определить, кто написал текст.

## Установка

Скопируй папку `stop-slop-ru` в один из каталогов:

- `~/.claude/skills/` — скилл работает во всех проектах;
- `.claude/skills/` — только в текущем проекте.

Claude Code подхватит его сам.

## Как пользоваться

Для ручного вызова используй `/stop-slop-ru` или попроси Claude: «почисти этот текст от слопа» или «проверь на ИИ-маркеры».

Есть и отдельный линтер — проверить файл без Claude. Запускай из папки скилла:

```sh
python3 scripts/stopslop.py text.md                       # проверить весь текст
python3 scripts/stopslop.py text.md --severity high       # высокий приоритет
python3 scripts/stopslop.py text.md --category phrases     # одна категория
python3 scripts/stopslop.py text.md --id em-dash-overuse   # один маркер
python3 scripts/stopslop.py --list                         # список всех маркеров
```

Нужен Python 3.9 или новее, без установки пакетов. Для CI: `--min-score N` вернёт код 1, если маркеров больше N.

Часть проверок смотрит не на фразу, а на весь текст. Оговорки и «умные» связки линтер флагует только серией: одна на статью — норма. Эвристика `section-template` ищет разделы, собранные по одному чертежу, и работает на тексте с заголовками `##`.

## Что внутри

- `SKILL.md` — правила редактуры и формат ответа.
- `markers.yaml` — все маркеры в одном файле (сейчас 59). Отсюда их берёт и человек, и линтер.
- `scripts/stopslop.py` — линтер.
- `scripts/selftest.py` — самопроверка корпуса: каждый regex ловит свои примеры и молчит на чистом тексте.
- `references/` — словарь фраз, разбор структур, примеры «было / стало».
- `CONTRIBUTING.md` — как добавить новый маркер.
- `CHANGELOG.md` — версии корпуса и история маркеров.

## Откуда взялось

Идею, структуру и шкалу оценки я взял из [stop-slop](https://github.com/hardikpandya/stop-slop) — спасибо автору. Русские маркеры собрал из разборов ИИ-текста 2025–2026: статьи на Habr и vc.ru, материалы «Грамоты», списки признаков в английской ([Signs of AI writing](https://en.wikipedia.org/wiki/Wikipedia:Signs_of_AI_writing)) и русской ([Признаки сгенерированности текста](https://ru.wikipedia.org/wiki/Википедия:Признаки_сгенерированности_текста)) Википедии, замер [Graphite](https://graphite.io/research/ai-tells), разбор [«Мела»](https://mel.fm/gramotnost/gramotny-otvet/7352084-eto-ne-prosto-oborot-eto-izdevatelstvo-5-otvratitelnykh-oshibok-kotoryye-vydayut-ii-v-tekste) о синтаксических кальках.

## Лицензия

MIT.
