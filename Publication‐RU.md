# Django Nova Wiki — комплект для 0.6.6

Готовы **18 технических страниц на английском**, навигация `_Sidebar.md` и
общий `_Footer.md`. Снимок проверен 9 декабря 2026 года по коммиту
`d6ff6f60fac5fe41bb2bc3dc8143db0ec587f119`, опубликованному релизу 0.6.6 и CI.

## Что включено

Описание библиотеки, установка, архитектура, конфигурация, Django/Pydantic,
DRF PATCH, кэширование, типизированный ORM, контекст, задачи, интеграции,
PostgreSQL persistence, тестирование, GC, безопасность и дорожная карта.

Разделены публичные возможности пакета, тестовое Invoice-приложение и планы.
Approval/snapshot, аудит отказов и публичный batch API не объявлены готовыми.

`pages/Home.md` — главная страница, которую можно вставить в редактор GitHub Wiki.
Остальные страницы ссылаются друг на друга по именам Wiki, без MkDocs-директив.
`manifest.json` фиксирует исходную версию и SHA-256 каждого Markdown-файла.

## Публикация без изменения защищённой main

Wiki — отдельный Git-репозиторий. Эти команды не меняют исходный репозиторий
django-nova, настройки защиты ветки, теги или пакет на PyPI.

1. В GitHub откройте `Artem7898/django-nova` → **Wiki**. Если страниц ещё нет,
   создайте первую страницу **Home**. Можно сразу вставить содержимое
   `pages/Home.md` из этого комплекта и сохранить страницу.
2. Откройте терминал **в распакованной папке комплекта**, где лежат этот README,
   `install_wiki.py`, `manifest.json` и папка `pages`.
3. Выполните проверку и установку в отдельный клон Wiki:

```bash
(
set -eu
nova_wiki_kit="$PWD"
test -f "$nova_wiki_kit/install_wiki.py"
test -f "$nova_wiki_kit/pages/Home.md"

nova_wiki_clone="$HOME/PycharmProjects/django-nova.wiki"
if [ ! -e "$nova_wiki_clone" ]; then
    git clone https://github.com/Artem7898/django-nova.wiki.git "$nova_wiki_clone"
fi

test -z "$(git -C "$nova_wiki_clone" status --porcelain)"
git -C "$nova_wiki_clone" pull --ff-only

python3 "$nova_wiki_kit/install_wiki.py" --wiki "$nova_wiki_clone"
python3 "$nova_wiki_kit/install_wiki.py" --wiki "$nova_wiki_clone" --apply
git -C "$nova_wiki_clone" diff --check
git -C "$nova_wiki_clone" status --short
)
```

Если установщик сообщает, что существующая `Home.md` отличается, сначала
просмотрите её. Для осознанной замены добавьте `--replace Home.md` в **оба**
вызова установщика. Для других страниц указывайте `--replace` отдельно. Патч
не удаляет чужие страницы; отличающиеся файлы заменяются только по явному флагу,
оригиналы сохраняются в соседней резервной папке.

Если клон уже содержит ваши изменения, сначала сохраните/закоммитьте их.
Не используйте `reset --hard`, `clean -fd` или force push ради установки.
При запросе HTTPS-аутентификации используйте настроенный credential manager или
разрешённую GitHub-аутентификацию; не вставляйте токен в URL или в этот файл.

## Просмотр, коммит и push

После проверки содержимого выполните из папки комплекта:

```bash
(
set -eu
nova_wiki_kit="$PWD"
nova_wiki_clone="$HOME/PycharmProjects/django-nova.wiki"

git -C "$nova_wiki_clone" diff --stat
git -C "$nova_wiki_clone" diff --check

# Добавляем только страницы, перечисленные в manifest.json.
python3 - "$nova_wiki_kit" "$nova_wiki_clone" <<'PY'
import json
import subprocess
import sys
from pathlib import Path

kit, wiki = map(Path, sys.argv[1:])
pages = list(json.loads((kit / "manifest.json").read_text())["pages"])
subprocess.run(["git", "-C", str(wiki), "add", "--", *pages], check=True)
PY

git -C "$nova_wiki_clone" diff --cached --check
git -C "$nova_wiki_clone" diff --cached --stat
git -C "$nova_wiki_clone" commit -m "docs: document Django Nova 0.6.6 contracts and operations"
git -C "$nova_wiki_clone" push
)
```

Клон использует фактическую ветку по умолчанию Wiki; `main`/`master` здесь не
задаются. После push проверьте Home, боковое меню, Mermaid и переходы страниц.
Не публикуйте служебные README, manifest, HTML-просмотр и установщик как страницы
Wiki. Основной protected-branch workflow не защищает отдельную историю Wiki
автоматически; право редактирования стоит оставить только участникам проекта.

## Три выявленные проблемы документации

1. `SECURITY.md` говорит Alpha, а пакет и релиз — Beta. В Wiki использована
   классификация пакета; исходную политику нужно исправить отдельным PR.
2. Исторические пункты ROADMAP местами не совпадают с уже завершёнными работами.
   В Wiki статус основан на текущем коде и специализированных тестах.
3. Test-only persistence/import легко принять за готовый публичный API. В каждом
   соответствующем разделе указаны границы и оставшиеся этапы approval/audit.

Дополнительно отмечены заглушки Redis/Celery task backends, ограничения routing,
различия двух `NovaSettings` и необходимость `pymemcache` у потребителя пакета.

## Обновление

Ссылки на исходники намеренно закреплены за ревизией 0.6.6. Для следующего релиза
обновляйте страницы, исходные ссылки, evidence и manifest вместе. Результаты
старых GC-экспериментов остаются историческими, с исходными версиями и датами.
Автоматическая синхронизация Wiki с MkDocs этим комплектом не устанавливается.