# GhostCandyEggMenu 3.0.0

Paper 1.21.4, Java 21. Меню яиц питомцев GhostCandy.

## Как это работает
- `/egg` (также `/eggs`, `/gg`) открывает чистое меню на 54 слота, без стёкол и декора.
- Четыре больших яйца в слотах 19, 21, 23, 25. Ниже, в слоте 40, большая золотая кирка. Если кирок нет, на её месте большой барьер. Книга EGG GUIDE в правом нижнем углу (слот 53).
- Большие предметы работают через модели `ghostcandy:eggmenu_egg_*`, `eggmenu_pickaxe`, `eggmenu_barrier` из ресурс-пака 3.0.0.
- Кирка виртуальная: выдаётся командой `egg give <игрок> pickaxe 1` (из DeluxeMenus) и хранится в `plugins/GhostCandyEggMenu/players.yml`. Одна кирка открывает одно яйцо.
- Яйца лежат в инвентаре (`egg give <игрок> common|rare|mythic|legendary 1`). При открытии яйцо и кирка списываются.
- Анимация идёт в самом меню (кадры из шрифта ресурс-пака). В конце питомец выдаётся через `ecopets give`.
- В каждом яйце два питомца, шанс 50 на 50:

| Яйцо | Питомцы |
|---|---|
| Обычное | tiger, skeleton |
| Редкое | blaze, sea_serpent |
| Мифическое | ravager, vampire |
| Легендарное | mancubus, ghost_wisp |

- Если питомец уже есть у игрока, он повторно не выпадает (`pets.avoid-duplicates` в config.yml). Когда есть оба питомца, яйцо не открывается и ничего не списывается.
- Если EcoPets отклонил выдачу, яйцо и кирка возвращаются.

## Команды
- `/egg` открыть меню
- `/egg status` яйца, кирки и состояние EcoPets
- `/egg version` версия плагина
- `/egg give <игрок> common|rare|mythic|legendary|pickaxe [кол-во]` (право `ghostcandyeggs.admin`)
- `/egg take <игрок> pickaxe [кол-во]`
- `/egg reload`

## Сборка на GitHub
Загрузите содержимое этой папки в корень репозитория: `build.gradle`, `settings.gradle`, `src/`, `.github/workflows/build.yml`. Actions соберёт `GhostCandyEggMenu-3.0.0.jar` (артефакт скачивается как zip, jar внутри).

## Установка
1. Остановите сервер.
2. Удалите из `plugins/` ВСЕ старые `GhostCandyEggs*.jar` (в том числе из `plugins/update/`).
3. Положите `GhostCandyEggMenu-3.0.0.jar`.
4. Замените ресурс-пак на `GhostCandyEggShop-ResourcePack-3.0.0.zip`.
5. Запустите сервер. В консоли должно быть «GhostCandyEggMenu 3.0.0 enabled».
6. Данные из `plugins/GhostCandyEggs/players.yml` (кирки и полученные питомцы) импортируются автоматически при первом запуске.

Плагин называется иначе, чем старый, чтобы старый jar нельзя было спутать с новым: если старый всё ещё стоит, в консоли будет красная строка, а `/egg version` покажет предупреждение.
