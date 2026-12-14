# skills-collection

Скиллы и плагины, которыми я пользуюсь в Claude (Desktop, мобильное приложение, Code), собранные в один маркетплейс плагинов.
Идея и `sync.sh` — из [fureunoir/skills-collection](https://github.com/fureunoir/skills-collection).

- `sources.txt` — откуда берётся каждый плагин: репозиторий на GitHub и путь в нём, или `-` для своего.
- `plugins/<name>/` — содержимое апстрима как есть. Плагин копируется целиком; голая папка скилла кладётся в `plugins/<name>/skills/<name>/`. Чужие плагины здесь не правим — `sync.sh` их перезапишет.
- `.claude-plugin/marketplace.json` — генерируется `sync.sh` из `sources.txt`.

## Подключить

- **claude.ai / Desktop:** Customize → Plugins → Add → Add marketplace → Add from a repository → `Xixona777/skills-collection`, затем Add на нужных плагинах.
- **Claude Code:** `claude plugin marketplace add Xixona777/skills-collection`, затем `/plugin` и ставишь нужные.

## Обновить

Нужны `git`, `jq`, `rsync` и `python3` с PyYAML.

```sh
./sync.sh            # или ./sync.sh humanizer
git diff --stat      # посмотреть, что поменялось: скиллы запускают скрипты на твоей машине
git commit -am "sync upstream" && git push
```

claude.ai сам не подтягивает пуши. После пуша: Plugins → `⋯` → Manage marketplaces → `skills-collection` → `⋯` → Check for updates. Claude Code: `claude plugin marketplace update`.

Флаг `--ipba`: если апстрим пропал, оставить уже скачанную копию.

## Добавить скилл

Добавь строку в `sources.txt` и запусти `./sync.sh <name>`. Свой скилл: строка с `-`, файл в `plugins/<name>/skills/<name>/SKILL.md`.
