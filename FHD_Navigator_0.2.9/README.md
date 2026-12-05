# FHD_Navigator (v0.2.9 Universal)

Мод серии **FHD_MODS** для **Space Rangers HD: A War Apart (Build 2.1.2500)**.

## Описание
Навигатор и плашка расчёта времени полёта/прыжков/дозаправок на карте галактики (чистый RScript + BlockPar, без DLL: `Panel[1]` `Size=1200,955`, `Priority=15`, `SyncLayout` ровно под нижней рамкой стандартной и больших карт).

## Состав исходников
- `ModuleInfo.txt` — метаданные мода (`CP1251 + CRLF`).
- `CFG/Main.txt`, `CFG/Rus/Lang.txt`, `CFG/CacheData.txt` — читаемые исходники BlockPar.
- `build.py` — скрипт сборки BlockPar `.dat` в одну команду.
- `.github/workflows/build.yml` — CI-проверка сборки на GitHub Actions.

## Нативные зависимости / WinAPI
Без нативных DLL (чистый RScript + BlockPar).

## Сборка в одну команду
```bash
python3 build.py
```
Скомпилированные `.dat` и бинарные ассеты не хранятся в ветке исходного кода и публикуются отдельно в **GitHub Releases**.
