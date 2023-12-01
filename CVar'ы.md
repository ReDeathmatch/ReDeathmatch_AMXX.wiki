Мод добавляет новые CVar'ы, для удобного конфигурирования.

С полным и актуальным списком можно ознакомиться с помощью команды:
```
amxx cvars ReDeathmatch; amxx cvars redm_
```
---
| Имя | Описание | Значение | Плагин |
| - | - | - | - |
| redm_version | **Системный**, отображает в Source Query информацию об использованном моде | `<версия_мода>` | ReDeathmatch |
| redm_healer | Кол-во HP, выдаваемое игроку (бонус) при убийстве соперника | `0...maxHealth` | ReDeathmatch |
| redm_healer_hs | Кол-во HP, выдаваемое игроку (бонус) при убийстве соперника в голову | `0...maxHealth` | ReDeathmatch |
| redm_sounds_distance | Минимальное расстояние (units) игрока от других, на котором он будет слышать выстрелы, шаги, и прочее. Используется для уменьшения шума, улучшения игрового опыта. | 0 - отключено или расстояние в `int` |ReDeathmatch  |
| redm_fade | Подсветка экрана для игроков при убийстве соперника | `boolean` | ReDeathmatch |
| redm_refill_ammo | Пополнение боеприпасов вооружения при убийстве соперника | `boolean` | ReDeathmatch |
| redm_hitsound | Звуковая индикация попадания по сопернику | `boolean` | ReDeathmatch |
| mp_damage_headshot_only | Включение режима Only-headshot для всех игроков | `boolean` | ReDeathmatch |
| redm_hide_other_deathnotice | Скрытие чужих событий убийства\смерти (deathnotice) для игроков | `boolean` | ReDeathmatch |
| redm_spawn_preset | Выбор предустановки для работы спавн-менеджера | `preset` - предустановленный; </br>`<preset_name>` - другой имплементированный | ReDeathmatch |
| redm_modes_switch | Выбор режима работы режима раундов (Multi-CFG) | `sequentially` - выбора по очереди; </br> `random` - случайный режим каждый раунд. | ReDeathmatch |
| redm_keep_weapon_slot | При возрождении и получении экипировки игроку восстанавливается последний используемый слот (оружие). | `boolean` | ReDeathmatch |
| redm_active | Отображение состояния работы мода | `boolean` | ReDeathmatch |
| mp_randomspawn | Рандомный спавн для игроков | `0` - отключено; </br> `1` - все команды будут спавниться в любых точках; </br> `2` - только T; </br> `2` - только CT | redm_spawns |
| mp_randomspawn_los | Проверять ли видимость противниками возрождаемого игрока перед спавном на точку | `boolean` | redm_spawns |
| mp_randomspawn_dist | Минимальная дистанция до противников перед спавном на точку | `int` | redm_spawns |

