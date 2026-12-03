# BaSYS.AI.KIT

## Русский

BaSYS.AI.KIT - готовый набор настроек, правил и skills для работы с BaSYS AI-инструментами.

Репозиторий содержит подготовленные конфигурации для:

- Cursor: `dist/cursor-template`
- OpenCode: `dist/opencode-template`
- Codex: `dist/codex-template`

[Выпуски на GitHub](https://github.com/BaSysTeam/BaSYS.AI.KIT/releases) · [История изменений](CHANGELOG.md)

### Использование

Чтобы подключить подготовленные настройки, просто скопируйте нужные папки из `dist` в папку вашего проекта.

Например, для Cursor:

```powershell
Copy-Item -Recurse -Force .\dist\cursor-template\.cursor C:\Path\To\Your\Project\
```

Для OpenCode:

```powershell
Copy-Item -Recurse -Force .\dist\opencode-template\.opencode C:\Path\To\Your\Project\
```

Для Codex:

```powershell
Copy-Item -Recurse -Force .\dist\codex-template\AGENTS.md C:\Path\To\Your\Project\
Copy-Item -Recurse -Force .\dist\codex-template\.agents C:\Path\To\Your\Project\
Copy-Item -Recurse -Force .\dist\codex-template\.codex C:\Path\To\Your\Project\
```

Также добавьте содержимое `dist/codex-template/gitignore.codex-snippet` в `.gitignore` целевого проекта.

После копирования откройте проект в выбранном AI-инструменте. Настройки, правила и skills будут находиться внутри папки проекта.

При обновлении BaSYS.AI.KIT удалите из проекта старые папки скилов этого набора, для которых появились одноимённые папки с префиксом `bs-`. Обычное копирование оставляет обе версии.
Так же обновите правила BaSYS в `.cursor/rules/`. Если вы правили старый файл, перенесите свои изменения в версию с префиксом `bs-` перед его удалением.

Для подключения к BaSYS MCP-серверу создайте файл с учетными данными на основе примера:

- `dist/cursor-template/.cursor/basys-credentials.example.json`
- `dist/opencode-template/.opencode/basys-credentials.example.json`
- `dist/codex-template/.codex/mcp/basys-credentials.example.json`

Не добавляйте реальные учетные данные в систему контроля версий.

Подробнее о подключении MCP-сервера:

- [Cursor](https://basysteam.github.io/BaSys.Docs/ru/integration/mcpCursor.html)
- [OpenCode](https://basysteam.github.io/BaSys.Docs/ru/integration/mcpOpenCode.html)
- Codex: `dist/codex-template/README.md`

## English

BaSYS.AI.KIT is a ready-to-use toolkit of configurations, rules, and skills for BaSYS AI tools.

The repository contains prepared configurations for:

- Cursor: `dist/cursor-template`
- OpenCode: `dist/opencode-template`
- Codex: `dist/codex-template`

[GitHub releases](https://github.com/BaSysTeam/BaSYS.AI.KIT/releases) · [Changelog (Russian)](CHANGELOG.md)

### Usage

To use the prepared settings, simply copy the required folders from `dist` into your project folder.

For Cursor:

```powershell
Copy-Item -Recurse -Force .\dist\cursor-template\.cursor C:\Path\To\Your\Project\
```

For OpenCode:

```powershell
Copy-Item -Recurse -Force .\dist\opencode-template\.opencode C:\Path\To\Your\Project\
```

For Codex:

```powershell
Copy-Item -Recurse -Force .\dist\codex-template\AGENTS.md C:\Path\To\Your\Project\
Copy-Item -Recurse -Force .\dist\codex-template\.agents C:\Path\To\Your\Project\
Copy-Item -Recurse -Force .\dist\codex-template\.codex C:\Path\To\Your\Project\
```

Also merge `dist/codex-template/gitignore.codex-snippet` into the target project `.gitignore`.

After copying, open the project in the selected AI tool. The settings, rules, and skills will be available inside the project folder.

When upgrading BaSYS.AI.KIT, remove the old skill folders from this kit that now have a matching folder with the `bs-` prefix. Copying the update leaves both versions in the project.
Apply the same update to BaSYS rules in `.cursor/rules/`. If you customized an old file, carry your changes over to the `bs-` version before removing it.

To connect to the BaSYS MCP server, create a credentials file based on the provided example:

- `dist/cursor-template/.cursor/basys-credentials.example.json`
- `dist/opencode-template/.opencode/basys-credentials.example.json`
- `dist/codex-template/.codex/mcp/basys-credentials.example.json`

Do not commit real credentials to version control.

More details about connecting the MCP server:

- [Cursor](https://basysteam.github.io/BaSys.Docs/ru/integration/mcpCursor.html)
- [OpenCode](https://basysteam.github.io/BaSys.Docs/ru/integration/mcpOpenCode.html)
- Codex: `dist/codex-template/README.md`
