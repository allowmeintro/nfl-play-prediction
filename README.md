# Финальный проект: Анализ данных NFL Play-by-Play (2009–2016)

**Автор:** allowmeintro  
**Дата сдачи:** 17 декабря 2025

## Описание проекта
Анализ датасета NFL Play-by-Play за 2009–2016 годы.  
**Задача:** Прогнозирование успеха розыгрыша (классификация is_success) для оценки эффективности стратегий команд.

## Структура проекта
nfl-play-prediction-final/
├── data/
│   └── raw/
│       └── nfl_sample_50k.csv          # Сэмпл 50k строк (для быстрого запуска)
│       └── NFL Play by Play 2009-2016 (v3).csv  # Полный датасет (скачать с Kaggle)
├── notebooks/
│   └── nfl_analysis.ipynb              # Основной Jupyter Notebook
├── images/                                 # Графики (создаются автоматически)
├── reports/                                # CSV-отчёты (создаются автоматически)
├── presentation.pptx                       # Презентация проекта
├── requirements.txt
├── .gitignore
└── README.md

## Как запустить проект
1. **Скачайте полный датасет** (если хотите запускать на полном):
   https://www.kaggle.com/datasets/maxhorowitz/nflplaybyplay2009to2016
   Положите файл в `data/raw/`

2. **Установите зависимости**:
   ```bash
   pip install -r requirements.txt

3. Запустите Jupyter Notebook: jupyter notebook

4. Откройте notebooks/nfl_analysis.ipynb

Репозиторий: https://github.com/allowmeintro/nfl-play-prediction-final

Первый запуск создаст сэмпл 50k строк (быстро)
Дальше всё работает мгновенно
Запустите Kernel → Restart & Run All

## Ключевые результаты

Лучшая модель: Random Forest (F1-score ≈ 0.90+ на сэмпле 50k строк)
Основные факторы успеха: ydstogo (расстояние), down (попытка), dd_ratio, field_zone (зона поля)
Все разделы выполнены: EDA, предобработка, визуализация, моделирование, интерпретация
Для демонстрации использован сэмпл 50k строк (полный датасет слишком большой для памяти)

Проект полностью воспроизводим. Все графики и таблицы сохраняются автоматически.