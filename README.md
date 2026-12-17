# Поездки жёлтых такси Нью-Йорка

Исследование связывает длительность и время поездок за январь 2024 года с осадками, погодными событиями и зарегистрированными ДТП. Этапы CRISP-DM и воспроизводимый код находятся в [ноутбуке](notebooks/taxi_analysis.ipynb). Требования и критерии оценки приведены в [методических указаниях](docs/Методические_указания_по_выполнению_КП_по_ТОБД.md).

| Источник | Формат и единица наблюдения | Локальный снимок в data/raw |
|---|---|---|
| [NYC TLC](https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page) | Parquet, одна поездка. Коды зон раскрывает справочник TLC | yellow_tripdata_2024-01.parquet, taxi_zone_lookup.csv |
| [NYPD Crashes](https://data.cityofnewyork.us/d/h9gi-nx95) | XML, одно зарегистрированное ДТП в городе | nypd_crashes_2024-01.xml |
| [Open-Meteo](https://open-meteo.com/en/docs/historical-weather-api) | JSON, почасовая погода для точки 40.758, −73.9855 в часовом поясе America/New_York | weather_nyc_2024-01.json |
| [NOAA Storm Events](https://www.ncei.noaa.gov/pub/data/swdi/stormevents/csvfiles/) | Свободный текст события или эпизода в годовом CSV, связанный с типом, зоной и интервалом | StormEvents_details-ftp_v1.0_d2023_c20261119.csv.gz, StormEvents_details-ftp_v1.0_d2024_c20260728.csv.gz |

Снимок ДТП получен через `https://data.cityofnewyork.us/resource/h9gi-nx95.xml` с условием `crash_date >= '2024-01-01' AND crash_date < '2024-02-01'`, сортировкой по collision_id и лимитом из COUNT(*) того же условия. Исходные снимки читаются локально. Очищенные файлы Parquet и база SQLite находятся в `data/processed/`. Пункт 2.3.4 собирает файл `taxi_analysis.sqlite` из восьми таблиц Parquet за одну транзакцию.

## Запуск

Из корня проекта в PowerShell при установленном Python:

```powershell
py -m venv .venv
.\.venv\Scripts\python.exe -E -m pip install -r requirements.txt
```

Открыть ноутбук:

```powershell
.\.venv\Scripts\python.exe -E -m notebook notebooks/taxi_analysis.ipynb
```

При первой загрузке выполните ячейки по порядку для подготовки базы SQLite. Если база уже загружена, достаточно выполнить ячейки раздела 2.6. Дашборд на Matplotlib и seaborn содержит восемь графиков, включая тепловую карту и кольцевую диаграмму, и общие фильтры Jupyter по боро, осадкам и ДТП. [Снимок дашборда](reports/figures/dashboard.png).
