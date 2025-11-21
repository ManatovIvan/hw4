# Парсер логов покупок

Анализ логов покупок и визитов пользователей.

## Запуск

```bash
python main.py
```

## Что делает

1. Читает `purchase_log.txt` (JSON) и создаёт словарь user_id → категория
2. Обрабатывает `visit_log.csv` построчно
3. Создаёт `funnel.csv` — визиты с покупками

## Входные файлы

**purchase_log.txt** — логи покупок (JSON по строкам):
```json
{"user_id": "1840e0b9d4", "category": "Продукты"}
```

**visit_log.csv** — логи визитов:
```csv
user_id,source
1840e0b9d4,other
```

## Результат

**funnel.csv** — визиты, где была покупка:
```csv
user_id,source,category
1840e0b9d4,other,Продукты
```

## Требования

Python 3.6+
