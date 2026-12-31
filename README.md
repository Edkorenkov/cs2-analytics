# cs2-analytics

Извлечение структурированных данных из демозаписей Counter-Strike 2.

Сейчас идёт этап CS2-001: одна демозапись, от исследования данных до Parquet.

## Запуск ноутбука

Нужен [uv](https://docs.astral.sh/uv/). Версию Python и зависимости он установит сам.

1. Распакуйте демозапись Ancient в `data/raw/fut-vs-natus-vincere-m1-ancient.dem` или укажите путь к ней в переменной `CS2_DEMO`. Файлы `.dem` в git не попадают.
2. Выполните:

```
uv sync
uv run jupyter lab notebooks/001-demo-exploration.ipynb
```
