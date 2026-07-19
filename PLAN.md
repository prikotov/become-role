# PLAN — become-role

**Статус:** WIP — scaffolding готово, экстракция резолвера pending.
**Владелец:** prikotov
**Назначение:** самодостаточный handoff — другой агент может продолжить отсюда без контекста прошлой сессии.

---

## Что это

`become-role` — крошечный fail-fast CLI: резолвит **роль** агента (markdown-персону) и **skills**, которые она декларирует, разворачивает граф зависимостей skills и выдаёт стандартный каталог `<available_skills>`, который агент читает по требованию. Это **конвенция + резолвер**, язык/агент-агностик (pi, codex, Claude Code, любой).

**Происхождение:** извлекается из `task-orchestrator` (модуль `AgentRole`, PHP, полностью покрыт тестами) в отдельный проект, который позже shipped как самодостаточный статический бинарник (без PHP-рантайма у пользователя).

---

## Текущее состояние (сделано)

- [x] Репо: `~/MyProjects/become-role/` (git, 2 коммита).
- [x] `composer.json` — `prikotov/become-role`, PHP ≥8.4, runtime: `symfony/console` ^8.0 + `symfony/yaml` ^8.0; dev: `phpunit/phpunit` ^10.5.
- [x] `composer install` OK; **11 пакетов runtime, без C-расширений** (YAML парсится pure-PHP `symfony/yaml`).
- [x] `SPEC.md` — контракт, проверенный по исходникам task-orchestrator.
- [x] `examples/` — роль `reviewer` + skill `deep-review` (`depends_on: [style-check]`) + `style-check`.
- [x] Тулчейн подтверждён end-to-end: `symfony/yaml` парсит frontmatter через regex-вырезку `^---\n(.*?)\n---\n` (как `FrontmatterYamlParser` в источнике).

---

## Контракт (кратко — полно в `SPEC.md`)

- **Роль:** файл `<role>.<locale>.md`; имя snake_case `^[a-z0-9_]+$`; frontmatter `skills: [...]`. Тело = личность (агент читает сам).
- **Skill:** каталог `<skills-dir>/<name>/SKILL.md`; имя по agentskills.io (`^[a-z0-9-]+$`, 1–64, без leading/trailing/double hyphen); frontmatter `name?`, `description!`, `depends_on?`.
- **Резолвер:** DFS по `depends_on`, **топопорядок** (зависимости раньше зависимого), дедуп по имени (первый выигрывает), детект циклов, fail-fast на отсутствии role/skill/description.
- **Вывод (stdout):** `Role: <name>` + `Role file: <rel-path>` + (если есть skills) заголовок + `<available_skills>` XML (name/description/abs-location, XML-escaped). Пустые skills → без блока. Ошибки → stderr + exit 1.
- **Локаль по умолчанию `en`** (не `ru`), вывод **английский** (см. «Принятые решения»).

---

## Источник для портирования (task-orchestrator, read-only reference)

`~/MyProjects/task-orchestrator/src/Module/AgentRole/`:

| Файл | Что брать |
|---|---|
| `Domain/Service/ResolveRoleSkillsService.php` | Ядро: DFS-резолвер (топопорядок, дедуп, циклы). |
| `Domain/Service/FormatSkillCatalogService.php` | XML-форматёр каталога. |
| `Infrastructure/Service/FilesystemLocateRoleFileService.php` | Поиск файла роли + приоритет локали. |
| `Infrastructure/Service/YamlLoadRoleFrontmatterService.php` | Чтение `skills:` роли. |
| `Infrastructure/Service/YamlLoadSkillFrontmatterService.php` | Чтение `name`/`description`/`depends_on` skill. |
| `Infrastructure/Component/Frontmatter/FrontmatterYamlParser.php` | regex-вырезка + `symfony/yaml`. |
| `Domain/ValueObject/{RoleNameVo,SkillNameVo,RoleMetadataVo,SkillMetadataVo}.php` | Правила валидации имён — копировать дословно. |

Тесты и фикстуры (переиспользуются дословно/с минимальной правкой namespace):
`~/MyProjects/task-orchestrator/tests/{Unit,Integration}/Module/AgentRole/**` + `tests/Integration/Module/AgentRole/Fixtures/**` (`sample_role.ru.md`, `skills/run-subagent`, `skills/epic-via-subagents`).

---

## План работ

### Phase 1 — Экстракция резолвера (ядро)

1. **Value objects** под namespace `Prikotov\BecomeRole\` в `src/`:
   `RoleNameVo`, `SkillNameVo`, `RoleMetadataVo`, `SkillMetadataVo`.
   *AC:* правила валидации имён идентичны источнику.
2. **`FrontmatterYamlParser`** (regex + `Symfony\Component\Yaml\Yaml`).
3. **Сервисы:** locate-role, load-role-frontmatter, load-skill-frontmatter, resolve-role-skills, format-skill-catalog.
   - **Отклонение от источника:** приоритет локали по умолчанию **`en`** (в источнике `ru`); оставить настраиваемым.
   - **Отклонение:** строки вывода **английские** (pi-canonical), не русские.
4. **Тонкий Application-вход + `bin/become-role`** (Symfony Console, одна команда):
   - args: `<role|file>`; options: `--roles-dir`, `--skills-dir`, `--base-path`, `--locale`, `--format=json|block`.
   - defaults: roles-dir `./roles` (fallback `.agents/roles`), skills-dir `./skills` (fallback `.agents/skills`), base-path = cwd, locale `en`.
   - *AC:* `bin/become-role reviewer --roles-dir=examples/roles --skills-dir=examples/skills` печатает `Role`/`Role file` + каталог, где **`style-check` стоит раньше `deep-review`** (топопорядок), exit 0.

### Phase 2 — Тесты

5. Порт unit-тестов (`RoleNameVo`, `SkillNameVo`, `ResolveRoleSkillsService`, `FormatSkillCatalogService`) — правка namespace + ожиданий под новые дефолты (locale `en`, английский вывод).
6. Порт integration-теста (`ResolveRoleSkillsStackIntegrationTest`) + фикстур.
7. E2E-тест: `bin/become-role reviewer` против `examples/` → assert топопорядок + exit 0.
   *AC:* `vendor/bin/phpunit` зелёный; coverage по резолверу и форматёру.

### Phase 3 — Полировка

8. README quickstart запускается как есть.
9. CI: GitHub Actions — `composer test` на push/PR.
10. Tag `v0.1.0`.

### Phase 4 — Статический бинарник (отдельное решение, НЕ начинать до Phase 1–3)

11. **Дериск:** throwaway-сборка микро-бинарника через `static-php-cli` (`spc build ... --build-micro`), запуск на этой машине **без** системного `php`, замер размера.
    *AC:* бинарник печатает тот же вывод, что `bin/become-role`; размер зафиксирован.
12. CI-матрица: сборка micro-бинарников под linux/macos/windows × x86_64/arm64 через `crazywhalecc/static-php-builder-action`; артефакты в release.

---

## Принятые решения

- **PHP-extract + ship через static-php-cli/micro.** Обоснование: минимум работы (код+тесты готовы), нет C-расширений (yaml — pure-PHP), home-stack Дмитрия.
- **Лицензия MIT, вендор `prikotov/`, PHP ≥8.4** — как в task-orchestrator.
- **Дефолты standalone расходятся с источником:** локаль `en` (не `ru`), вывод английский (не русский) — иначе глобальный инструмент ведёт себя странно и модель видит не-pi-canonical структуру.

## Открытые решения (confirm с prikotov)

1. Финальное имя репо/бинарника — `become-role` (дефолт) vs `agent-roles` / `role-skills`. До пуша в GitHub переименование тривиально.
2. GitHub-аккаунт/org для публикации.
3. Связь с task-orchestrator на перспективу: независимая реализация (текущий план) vs позже пусть task-orchestrator зовёт этот тул.

---

## Не-цели (non-goals)

- Никакой **runtime-зависимости** от task-orchestrator.
- Никакой **глобальной авторазгрузки skills** — skills role-scoped по декларации.
- Phase 4 (бинарник) gated за собственным дериском — не трогать до закрытия Phase 1–3.

---

## Быстрые проверки (для следующего агента)

```bash
cd ~/MyProjects/become-role
composer install                                 # → ok
vendor/bin/phpunit                               # → green (после Phase 2)
bin/become-role reviewer \
  --roles-dir=examples/roles --skills-dir=examples/skills
# → Role: reviewer / Role file: … / <available_skills> с style-check ПЕРЕД deep-review

bin/become-role nonexistent                      # → exit 1, diagnostic в stderr
# цикл depends_on во временной фикстуре          # → exit 1
```
