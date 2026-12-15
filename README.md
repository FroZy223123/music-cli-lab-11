# Music CLI — лабораторные работы №10–11

Консольное приложение для загрузки музыкального плейлиста из JSON, фильтрации треков и вывода статистики. Проект продолжает лабораторную работу №10 (вариант `Closure_5`, предметная область «Треки / плейлист») и дополняется отладкой, журналированием и профилированием в лабораторной работе №11.

## Возможности

- фильтрация по жанру, длительности и диапазону BPM;
- последовательное применение нескольких фильтров;
- анализ плейлиста и история применённых фильтров;
- вывод статистики;
- загрузка и сохранение данных в JSON;
- журналирование событий и ошибок;
- автоматические тесты.

## Структура проекта

```text
music-cli/
├── main.py
├── input.json
├── output.json
├── src/musiccli/
│   ├── analyzers/analyzer.py
│   ├── decorators/tools.py
│   ├── factories/transformers.py
│   └── pipeline/processor.py
├── tests/
├── examples/demo_usage.sh
├── REPORT_DEBUGGING.md
├── REPORT_PROFILING.md
├── README.md
├── LICENSE
└── requirements.txt
```

## Требования и установка

- Python 3.10 или новее;
- внешние зависимости не требуются.

```bash
python -m venv .venv
```

Windows:
```powershell
.venv\Scripts\activate
```

Linux/macOS:
```bash
source .venv/bin/activate
```

## Запуск

```bash
python main.py
```

Параметры командной строки:

```text
-i, --input PATH       входной JSON (по умолчанию input.json)
-o, --output PATH      выходной JSON (по умолчанию output.json)
-m, --mode MODE        process, analyze или stats
--genre GENRE          оставить треки указанного жанра
--max-seconds N        максимальная длительность в секундах
--bpm MIN MAX          включительный диапазон BPM
-v, --verbose          показывать DEBUG-сообщения в консоли
--log-file PATH        путь к файлу журнала (по умолчанию data/app.log)
```

Примеры:

```bash
python main.py --genre rock
python main.py --max-seconds 300 --bpm 100 150
python main.py --mode analyze --genre pop
python main.py --mode stats
python main.py -i input.json -o output.json --genre rock --verbose
```

## Формат входных данных

Корневой элемент JSON — массив объектов. Каждый трек содержит поля `title`, `genre`, `duration` и `bpm`:

```json
[
  {"title": "Название трека", "genre": "rock", "duration": 180, "bpm": 120}
]
```

## Тестирование

Из корневого каталога:

```bash
python -m unittest discover -s tests -v
```

## Логирование

Сообщения уровня DEBUG и выше записываются в файл `data/app.log`. В консоль выводятся INFO и выше; параметр `--verbose` включает вывод DEBUG. Декоратор `log_calls` регистрирует вызов, результат и исключение; `retry` сообщает о неудачных попытках; `MusicPipeline` записывает начало, каждый шаг и завершение обработки.

## Отладка и профилирование (ЛР №11)

Отчёты:

- [REPORT_DEBUGGING.md](REPORT_DEBUGGING.md) — проверка логики и инструкция по пошаговой отладке в IDE;
- [REPORT_PROFILING.md](REPORT_PROFILING.md) — результаты `timeit` и `cProfile`.

Пример профилирования:

```bash
python -m cProfile -s cumulative main.py -i input.json --mode process

Сообщения выводятся в консоль и записываются в `data/app.log`. При `--verbose` включается уровень DEBUG.

## Использование исходного кода ЛР №8
Сохранены четыре основные части: фабрики-замыкания фильтров, декораторы `log_calls`/`count_calls`/`retry`, класс `Playlist` и класс `MusicPipeline`. Демонстрационный сценарий вынесен из библиотечных модулей в CLI.
