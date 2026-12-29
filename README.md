# bloodchanger v0.1

Простой **external** ESP для Dota 2 на языке [Blood](https://github.com/anomalyco/blood) (0.0.26).

Внешний процесс: никакой инъекции, хуков и записи в память игры. Чит только читает
`dota2.exe` через `ReadProcessMemory` (хендл открывается с `PROCESS_VM_READ`) и рисует
поверх окна игры в собственное полупрозрачное click-through окно.

## Что умеет (v0.1)

- **Hero ESP**: бокс на каждого героя, полоса HP, полоса маны, имя героя, уровень, расстояние.
- **Цвет по команде**: союзники и враги разными цветами, нейтральные юниты и сам локальный герой не рисуются.
- **Иллюзии** помечаются `(illu)`.
- **Оверлей**: layered-окно (`WS_EX_LAYERED | WS_EX_TRANSPARENT | WS_EX_TOPMOST | WS_EX_NOACTIVATE | WS_EX_TOOLWINDOW`),
  не забирает фокус, пропускает клики, следует за клиентской областью окна Dota 2,
  прячется, когда игра не в фокусе / свёрнута / закрыта.
- **Автопоиск смещений**: сигнатуры в `client.dll` + запасные RVA; поиск view-matrix для 7.42+
  (статической матрицы больше нет, матрица ищется в объекте `CDOTAViewRender` и объектах, на которые он ссылается).
- **Конфиг**: `config.json` (все ключи опциональны), горячие клавиши, цвета, FPS, масштаб текста.
- **Диагностика**: понятный вывод в консоль (attach, источник оффсетов, найденная матрица, периодическая строка `diag:`).
- **`--demo`**: рисует фейковых героев на оверлее, чтобы проверить отрисовку без запущенной Dota 2.

## Требования

- Windows 10/11 x64.
- Dota 2 в режиме **Borderless Window** (в exclusive fullscreen оверлей может не отображаться).
- Запускайте `bloodchanger.exe` с теми же правами, что и Dota 2 (если Steam/Dota запущены от администратора — тоже от администратора).
- Для сборки: Blood 0.0.26, Clang 16+ (`BLOOD_CC`), `lld-link` / MSVC Build Tools / Windows SDK.

## Сборка и запуск

```powershell
$b = "$env:LOCALAPPDATA\Programs\Blood\bin"
$env:Path = "$b;$env:Path"
$env:BLOOD_CC = "C:\Program Files\LLVM\bin\clang.exe"

blood check
blood lint
blood test
blood build bloodchanger.main --release -o bloodchanger.exe

.\bloodchanger.exe          # обычный режим: ждёт окно Dota 2
.\bloodchanger.exe --demo   # проверка оверлея без игры (~10 секунд)
```

Запускать `bloodchanger.exe` из папки проекта (или из любой папки — `config.json` создаётся в текущей рабочей папке).

## Управление

| Клавиша по умолчанию | Действие |
|---|---|
| `F6` | вкл/выкл ESP (сам оверлей со строкой статуса остаётся) |
| `F7` | показывать/скрывать союзников |
| `F8` | выход |

Клавиши меняются в `config.json` (`toggle_key`, `allies_key`, `exit_key` — виртуальные коды Win32, например `117` = F6).

## config.json

Создаётся при первом запуске. Любой ключ можно удалить — возьмётся значение по умолчанию.

| Ключ | По умолчанию | Смысл |
|---|---|---|
| `esp_enabled` | `true` | включить ESP |
| `show_allies` | `true` | рисовать союзников |
| `show_enemies` | `true` | рисовать врагов |
| `show_names` | `true` | имя героя над боксом |
| `show_distance` | `true` | расстояние под боксом (и уровень слева) |
| `show_mana` | `true` | полоса маны |
| `show_hp_text` | `false` | числовое `HP / MaxHP` над полосами |
| `max_distance` | `0.0` | не рисовать дальше этого расстояния (0 = без лимита) |
| `toggle_key` / `allies_key` / `exit_key` | `117` / `118` / `119` | F6 / F7 / F8 |
| `fps` | `144` | целевой FPS оверлея (15..360) |
| `text_scale` | `2` | масштаб шрифта 5×7 (1..5) |
| `ally_color` | `#46E36B` | цвет союзников |
| `enemy_color` | `#FF4655` | цвет врагов |
| `hp_color` | `#3CE05A` | цвет полосы HP |
| `mana_color` | `#3C8CFF` | цвет полосы маны |
| `text_color` | `#FFFFFF` | цвет текста |
| `bar_bg_color` | `#10141A` | фон полос |

Цвета — `#RRGGBB`. Конфиг читается один раз при старте; после правки перезапустите `bloodchanger.exe`.

## offsets.json (патч-зависимые данные)

Встроенные значения соответствуют **Dota 2 client 7052 (7.42a, 24 декабря 2026)**.
`offsets.json` в корне содержит те же значения — это шаблон: после патча игры достаточно
поправить изменившиеся ключи в `offsets.json` (остальные подхватятся по умолчанию), пересобирать не нужно.

Ключевые значения:

| Ключ | Значение (7052) | Откуда |
|---|---|---|
| `entity_system_rva` | `0x7262740` (119940928) | `dwEntityList` / `dwGameEntitySystem` дампа |
| `view_render_rva` | `0x6ED14F8` (116200696) | `dwViewRender` дампа |
| `entity_system_first_identity` | `0x210` | linked list идентичностей `CGameEntitySystem` |
| `identity_next` | `0x60` | `m_pNext` в `CEntityIdentity` |
| `identity_schema` | `0x8` | `m_pClassBinding` |
| `identity_handle` | `0x10` | `CHandle` |
| `schema_class_name` | `0x38` | `CSchemaClassBinding::m_pszClassName` (проверяется `C_DOTA_BaseNPC_Hero`) |
| `origin_offset` / `origin_fallback_offset` | `0xD0` / `0x10` | `m_vecAbsOrigin` / `m_vecOrigin` в `CGameSceneNode` |
| `m_iHealth` / `m_iMaxHealth` | `0x34C` / `0x348` | `C_BaseEntity` |
| `m_iTeamNum` | `0x3E7` (u8) | `C_BaseEntity` |
| `m_pGameSceneNode` | `0x330` | `C_BaseEntity` |
| `m_flMana` / `m_flMaxMana` | `0xD60` / `0xD64` | `C_DOTA_BaseNPC` |
| `m_iCurrentLevel` | `0xCFC` | `C_DOTA_BaseNPC` |
| `m_bIsIllusion` | `0xD88` | `C_DOTA_BaseNPC` |
| `m_iHeroID` | `0x1E98` | `C_DOTA_BaseNPC_Hero` |
| `m_bIsLocalPlayerController` | `0x778` | `CBasePlayerController` |
| `m_hAssignedHero` | `0x914` | `C_DOTAPlayerController` |

Сигнатуры (ищутся в `client.dll`, смещение RIP-относительное: disp на `+3`, следующая инструкция на `+7`):

- `entity_system_sig`: `48 8B 1D ? ? ? ? 48 89 1D ? ? ? ? 4C 63 B3` → глобальный указатель на `CGameEntitySystem`
- `entity_system_sig_alt`: `48 89 0D ? ? ? ? E9 ? ? ? ? CC` (запасная)
- `view_render_sig`: `48 89 05 ? ? ? ? 48 8B C8 48 85 C0` → глобальный указатель на `CDOTAViewRender`
- `view_matrix_sig`: `48 8D 0D ? ? ? ? 48 C1 E0 06` → статическая view-matrix (в 7.42+ не находится, оставлена для старых сборок)

Если сигнатура не найдена, используется `entity_system_rva` / `view_render_rva`.

### View matrix в 7.42+

В 7.42 статической матрицы больше нет: проекция читается из view-объекта. Поэтому:

1. Если задан `view_render_matrix_offset` (не 0) — матрица читается по адресу `[client.dll + view_render_rva] + offset`.
2. Если найдена статическая матрица (`view_matrix_sig` или `legacy_view_matrix_rva`) и она валидна — берётся она.
3. Иначе `bloodchanger` читает объект `CDOTAViewRender` (до 64 КБ), сканирует его, затем объекты, на которые он ссылается (глубина 2).
   Кандидат — 16 float-ов, которые:
   - имеют последнюю строку `[0, 0, 0, 1]`;
   - дают отношение масштабов `sy / sx ≈ width / height` (перспективная проекция);
   - проецируют локального героя в центральную часть экрана;
   - поднимают мировую `+Z` вверх по экрану, а `-Z` вниз;
   - сохраняют адекватные координаты соседних точек в ±160 юнитов.
   Лучший кандидат (ближе всего `norm(row2) ≈ 1` и `sy/sx ≈ aspect`) кешируется, дальше читается каждый кадр.

Адрес найденной матрицы печатается в консоль: `view matrix found at 0x...`. Если поиск не
удался, в HUD будет `hero found; searching for the view matrix...` — откройте консоль, посмотрите
строку `diag:` и при необходимости задайте `view_render_matrix_offset` вручную.

## Консольный вывод

```
bloodchanger v0.1 - Dota 2 external ESP (read-only)
hotkeys: F6 toggle ESP | F7 allies | F8 exit
config: fps=144 scale=2 ESP=ON allies=ON enemies=ON
waiting for Dota 2 window...
Dota 2 window found: hwnd=... pid=...
attached to dota2.exe pid=... | client.dll=0x... | entity system=0x...
offsets: entity_system=sig view_render=sig matrix=static|view-render-scan
view matrix found at 0x...
diag: heroes=10 local=true team=2 matrix=true engine=0x...
```

`diag:` печатается раз в 5 секунд, пока игра в фокусе:
- `heroes=0` / `local=false` при запущенной игре → скорее всего устарели оффсеты/сигнатуры (`offsets.json`);
- `local=true`, `matrix=false` → не нашлась view matrix (см. раздел выше);
- `heroes` сильно больше 10 (например, 11–12) — учитываются и иллюзии/клонов, это нормально.

## Как это устроено

| Файл | Назначение |
|---|---|
| `main.blood` | точка входа, главный цикл, горячие клавиши, HUD, режим `--demo` |
| `win32.blood` | `extern service Win32` (kernel32/user32/gdi32) и `Crt` (memset/memcpy), структуры и константы Win32 |
| `memory.blood` | `ReadProcessMemory`-обёртки, поиск модуля через Toolhelp32 |
| `scanner.blood` | парсер сигнатур (`48 8B ? ...`), поиск в образе, разрешение RIP-relative адресов |
| `dota.blood` | attach, обход списка сущностей, чтение героев/контроллера, обновление полей, поиск view matrix |
| `matrix.blood` | `Matrix4`, world-to-screen, проверка и оценка кандидатов, `find_matrix_in` |
| `esp.blood` | модель `Hero`/`EspBox`, `build_esp` (фильтры, геометрия), `draw_esp` (раскладка и отрисовка) |
| `render.blood` | софтверный 2D-рендер в `Vec<u32>` (fill/blend/outline/текст), `Image` |
| `font.blood` | растровый шрифт 5×7 (ASCII 32..126), 5 байт-столбцов на символ |
| `color.blood` | `Color`, парсинг `#RRGGBB`, premultiplied BGRA |
| `overlay.blood` | layered-окно, DIB-секция, `UpdateLayeredWindow`, скрытие/показ |
| `config.blood`, `offsets.blood` | дефолты + JSON-загрузка с частичными ключами |
| `heroes.blood` | `m_iHeroID` → имя героя (1..145 + fallback `Hero #id`) |
| `geometry.blood` | `Vec3`, `Vec2` |
| `*_tests.blood` / `test`-блоки | 35 тестов, включая «живые» self-тесты через настоящий `ReadProcessMemory` |

Поток данных в кадре:

1. `OpenProcess(PROCESS_VM_READ)` → `client.dll` → чтение образа → поиск сигнатур → `CGameEntitySystem*`.
2. Каждые 250 мс — обход linked list идентичностей: ищем `C_DOTAPlayerController` с `m_bIsLocalPlayerController = 1`
   (даёт handle назначенного героя) и всех `C_DOTA_BaseNPC_Hero` (поля читаются из сущности).
   Между полными обходами быстрые поля (HP/мана/позиция/уровень) перечитываются каждый кадр; при ошибке — внеочередной обход.
3. Пока локальный герой не найден, view matrix не ищется (без героя нельзя проверить кандидата).
4. `build_esp` → `draw_esp` → `img.clear()` → `UpdateLayeredWindow`.
5. Кадр укладывается в `1000 / fps` мс.

## Тесты

```powershell
blood test          # 35 тестов: сканер, матрица, ESP-геометрия, рендер, JSON, live self-тесты
blood check
blood lint          # 0 замечаний
```

`dota_live_tests.blood` создаёт в памяти процесса фейковую «Доту» (контроллер, локальный герой,
живой враг, мёртвый враг, scene node, schema binding, цепочка строк класса, объект view render
со ссылкой на per-view объект с матрицей) и прогоняет через настоящие Win32-вызовы:
`OpenProcess` → `ReadProcessMemory` → `scan_entities` → `build_esp` → `refresh_hero` →
`discover_matrix`. Это проверяет всю связку чтения памяти, оффсетов и поиска матрицы без игры.

## Ограничения и риски

- **Патчи**: Dota 2 обновляется часто; оффсеты и сигнатуры из 7052 могут перестать подходить после
  следующего патча. Тогда обновите `offsets.json` по свежему дампу (см. ниже) или пересоберите с новыми дефолтами.
- **View matrix 7.42+**: поиск эвристический. Если матрица не находится или находится неверно
  (боксы «плывут»), задайте `view_render_matrix_offset` вручную.
- **Exclusive fullscreen**: layered-оверлей может быть не виден; используйте Borderless Window.
- **VAC**: чтение памяти внешним процессом — минимальный, но не нулевой риск. Чит ничего не пишет в игру.
  Не используйте на аккаунтах, которые боитесь потерять.
- **Live-проверка**: в среде разработки Dota 2 не запущена, поэтому реальный матч не проверялся;
  проверены оверлей (`--demo`), рендер, сканер и чтение памяти на синтетическом макете.
  Если в игре что-то не так — пришлите строки `attached ...`, `offsets: ...` и `diag: ...` из консоли.

## Откуда оффсеты и куда смотреть после патча

- Свежие дампы (offsets.json, interfaces, схемы `client_dll.json` с полями классов):
  [Anroshka/dota2-dumper](https://github.com/Anroshka/dota2-dumper) (снапшот 7052 от 24.12.2026)
  и [ikhsanprasetyo/dota2dumped](https://github.com/ikhsanprasetyo/dota2dumped).
- Раскладка `CEntityIdentity` / `CGameEntitySystem` / `CBaseEntity`:
  [Wolf49406/Dota2Patcher](https://github.com/Wolf49406/Dota2Patcher).
- Соответствие ключей `offsets.json` полям дампа:
  `dwEntityList`/`dwGameEntitySystem` → `entity_system_rva`, `dwViewRender` → `view_render_rva`,
  поля `C_BaseEntity` / `C_DOTA_BaseNPC` / `C_DOTA_BaseNPC_Hero` / `CBasePlayerController` /
  `C_DOTAPlayerController` из `client_dll.json` → `m_iHealth`, `m_iMaxHealth`, `m_iTeamNum`,
  `m_pGameSceneNode`, `m_flMana`, `m_flMaxMana`, `m_iCurrentLevel`, `m_bIsIllusion`, `m_iHeroID`,
  `m_bIsLocalPlayerController`, `m_hAssignedHero`. В дампе смещения полей десятичные — в `offsets.json` можно писать как `0x34C` или `844`.
