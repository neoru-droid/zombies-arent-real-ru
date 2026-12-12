# Zombies Aren't Real - Русификатор

Кампания, снаряжение, редактор карт и мутаторов, Мастерская и кооператив до 4 игроков (`v2.3`, патч `0.46.6`, сборка Steam `27320262`, Windows и Steam Deck).

## Скачать
**[Скачать русификатор v2.3 (ZIP)](https://github.com/neoru-droid/zombies-arent-real-ru/releases/latest)** · **VirusTotal:** [0/65](https://www.virustotal.com/gui/file/4b1700a9155112d29a8810460795b1938894d00a2f6519282114be671f1a52e7) · [Все версии](https://github.com/neoru-droid/zombies-arent-real-ru/releases) · [Как установить](#установка) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3840725363)

![Zombies Aren't Real - Русификатор](docs/screenshots/cover_wide.png)

## Установка
1. **Windows:** закройте игру, распакуйте архив целиком и запустите `ZombiesArentReal-RU-Install.bat` -> **«Установить русификатор»**. Если игра установлена не в Steam или в нестандартной папке, выберите её кнопкой **«Обзор...»** в окне установщика.
2. **Steam Deck / Linux:** распакуйте архив целиком и выполните `chmod +x install-steamdeck.sh && ./install-steamdeck.sh`.
3. **Откат:** кнопка **«Вернуть оригинал»** в том же установщике. После обновлений игры запустите установку повторно.

<details>
<summary>Перевод названий 7 мутаторов (в игре остаются на английском)</summary>

- **From the Edges** (С краёв карты): орда идёт с краёв карты волнами по нажатию «К БОЮ».
- **Inside the Walls** (За стенами): гарнизоны, снайперы, миномёты и турели только в безопасных зонах; +10% денег.
- **Landmark City** (Город ориентиров): вдвое больше особых зданий, -35% денег за этап.
- **No Safe Zones** (Без безопасных зон): оборона только орудиями, минами и стенами; +25% очков навыков.
- **Recharging Arsenal** (Восполняемый арсенал): отряды на 40% дороже, но способности перезаряжаются.
- **Swimmer Season** (Сезон пловцов): втрое больше пловцов из котлов орды; +15% денег.
- **Tough Horde** (Живучая орда): у зомби 5 ед. здоровья со старта (предел 40 вместо 30); +35% денег.

</details>

<details>
<summary>Открыть игровые кадры (5)</summary>

![Главное меню и выбор кампании](docs/screenshots/guide_1_main_menu.png)
![Планирование обороны и нижняя панель](docs/screenshots/guide_2_planning_hud.png)
![Бой с ордой в городе](docs/screenshots/guide_3_battle_action.png)
![Настройки и выбор шрифта](docs/screenshots/guide_4_mutators_fonts.png)
![Снаряжение, способности и перки](docs/screenshots/guide_5_upgrades_or_endscreen.png)

</details>

## Обновления
- **[v2.3](https://github.com/neoru-droid/zombies-arent-real-ru/releases/tag/v2.3.0)** - адаптация под версию `0.46.6` (`27320262`): переведены кооператив до 4 игроков (общие и раздельные средства), редактор мутаторов, скрипты кампаний, скорость 8x и кнопка дальности; обновлён WPF-установщик.
- **[v2.2](https://github.com/neoru-droid/zombies-arent-real-ru/releases/tag/v2.2.0)** - исправлен полный откат настроек и файла локализации при удалении русификатора.
- **[v2.1](https://github.com/neoru-droid/zombies-arent-real-ru/releases/tag/v2.1.0)** - открытый WPF-установщик для Windows и обновлённый `install-steamdeck.sh`.
- **[v2.0](https://github.com/neoru-droid/zombies-arent-real-ru/releases/tag/v2.0.0)** - патч `0.45.1` (`26920962`, Update #3): допереведены новые пункты (VSync, автопауза, архивные таблицы лидеров, круглые здания, покрытия грунта, зоны без вспышки, «Мои карты», языки Мастерской Steam), открытые словари в `translations/` и [паспорт терминологии](WORLD_BIBLE.md).
- **[v1.3](https://github.com/neoru-droid/zombies-arent-real-ru/releases/tag/v1.3.0)** - патч `0.44.0` (`26799228`): допереведены новые тексты эвакуации, Ганшипа и кооператива.
- **[v1.2](https://github.com/neoru-droid/zombies-arent-real-ru/releases/tag/v1.2.0)** - правки снаряжения и подсказок гарнизона.
- **[v1.1](https://github.com/neoru-droid/zombies-arent-real-ru/releases/tag/v1.1.0)** - адаптация под `0.43.1` и обновлённый установщик.
- **[v1.0](https://github.com/neoru-droid/zombies-arent-real-ru/releases/tag/v1.0.0)** - первый выпуск перевода текста и шрифтов.

## Обратная связь и правки перевода
Перевод сделан нейросетью и проверен в игре. Найдёте опечатку или косяк - пишите в [Issues](https://github.com/neoru-droid/zombies-arent-real-ru/issues), поправлю.
Исходные словари открыты в папке [translations/](translations/) под лицензией MIT - правки можно предложить через Pull Request прямо в браузере на GitHub (участников разборов и PR указываю в истории обновлений).

[Релизы](https://github.com/neoru-droid/zombies-arent-real-ru/releases) · [MIT](LICENSE) · Автор: `neoru-droid`

## Другие бесплатные русификаторы

- [Am I Nima](https://github.com/neoru-droid/am-i-nima-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3847378430)
- [Rekindled: Cozy Tavern Life](https://github.com/neoru-droid/rekindled-ru)
- [The Magus Circle](https://github.com/neoru-droid/the-magus-circle-ru)
- [Playrooms](https://github.com/neoru-droid/playrooms-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3844623165)
- [Deleted Wiki: Clean Up the Lost Files](https://github.com/neoru-droid/deleted-wiki-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3842897222)
- [Frontier Tale](https://github.com/neoru-droid/frontier-tale-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3840837132)
- [We March as One](https://github.com/neoru-droid/we-march-as-one-ru) · [Руководство в Steam](https://steamcommunity.com/sharedfiles/filedetails/?id=3840161059)
