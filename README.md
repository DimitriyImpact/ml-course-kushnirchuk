# 🎓 ML Course — Портфолио проектов

**Студент:** Кушнирчук Дмитрий  
**Группа:** АСОиУбз-23-1 (ЗФО)  
**Дисциплина:** Машинное обучение (продвинутый уровень)  
**Учебный год:** 2025/2026  
**GitHub:** [DimitriyImpact](https://github.com/DimitriyImpact)  
**Email:** demon666761@gmail.com

> Единый репозиторий со всеми тремя модулями курса. Каждый модуль — отдельная
> папка с ноутбуком на 14 разделов, данными, обученными моделями, метриками и
> графиками.

## 📚 Модули курса

| # | Модуль | Тема | Статус | Ссылка |
|---|--------|------|--------|--------|
| 1 | `module-1-titanic` | EDA + бинарная классификация | ✅ Готово | [Открыть](./module-1-titanic/) |
| 2 | `module-2-house-prices` | Предобработка + регрессия | ✅ Готово | [Открыть](./module-2-house-prices/) |
| 3 | `module-3-churn` | Ансамблевые методы | ✅ Готово | [Открыть](./module-3-churn/) |
| 4 | `module-4-features` | Инженерия признаков | ⏳ Ожидается | — |
| 5 | `module-5-timeseries` | Временные ряды | ⏳ Ожидается | — |
| 6 | `module-6-neural` | Нейросетевые архитектуры | ⏳ Ожидается | — |
| 7 | `module-7-mlops` | MLOps и деплой | ⏳ Ожидается | — |

## 📊 Сводная таблица результатов

| Модуль | Лучшая модель | Основная метрика | Дата сдачи |
|--------|---------------|------------------|------------|
| 1 | Logistic Regression (доп. MLP-нейросеть) | ROC-AUC = **0.8535** | 2026-12-10 |
| 2 | Lasso | R² = **0.9224**, RMSE = **$19,305** | 2026-12-10 |
| 3 | LightGBM (Optuna) | ROC-AUC = **0.8465** | 2026-12-10 |

## 🗂️ Структура репозитория

```text
ml-course-kushnirchuk/
├── README.md
├── .gitignore
├── module-1-titanic/
│   ├── README.md
│   ├── notebook.ipynb
│   ├── data/          # train.csv, test.csv, titanic_info.md
│   ├── models/        # lr, dt, nn, scaler, encoders, metrics
│   ├── examples/      # EDA, ROC, confusion matrix, feature importance
│   └── requirements.txt
├── module-2-house-prices/
│   ├── README.md
│   ├── notebook.ipynb
│   ├── data/          # train.csv, test.csv, house_prices_info.md
│   ├── models/        # lr, ridge, lasso, enet, gb, scaler, preprocessor
│   ├── examples/
│   └── requirements.txt
└── module-3-churn/
    ├── README.md
    ├── notebook.ipynb
    ├── data/          # telco_churn.csv, churn_info.md
    ├── models/        # rf, xgb, lgbm, cat, best, encoders, metrics
    ├── examples/      # EDA, ROC, SHAP, feature importance
    └── requirements.txt
```

## 🚀 Как воспроизвести

```bash
git clone https://github.com/DimitriyImpact/ml-course-kushnirchuk.git
cd ml-course-kushnirchuk
pip install -r module-1-titanic/requirements.txt
jupyter notebook
```

Каждый ноутбук запускается **из папки своего модуля** — все пути внутри
относительные (`data/...`, `models/...`, `examples/...`).

## 🧠 Что демонстрирует каждая работа

| Модуль | Навыки |
|--------|--------|
| 1 | EDA, обработка пропусков, feature engineering, Logistic Regression, Decision Tree, MLP-нейросеть, ROC-AUC, сохранение модели |
| 2 | обработка выбросов, log1p-преобразование цели, Ridge/Lasso/ElasticNet, GridSearchCV, остатки, функция предсказания цены |
| 3 | Random Forest, XGBoost, LightGBM, CatBoost, Optuna, SHAP, дисбаланс классов, бизнес-интерпретация |

## 📦 Артефакты

В каждом модуле сохранены:
- обученные модели в `.pkl` (joblib);
- `feature_cols.json` с порядком признаков;
- `metrics.json` со всеми метриками;
- графики в `examples/`;
- `README.md` с результатами и инструкцией по запуску.

Модели можно загрузить по raw-ссылке GitHub без переобучения — примеры есть
в разделах 11–12 каждого ноутбука.

## 📬 Контакты

- GitHub: [DimitriyImpact](https://github.com/DimitriyImpact)
- Email: demon666761@gmail.com
