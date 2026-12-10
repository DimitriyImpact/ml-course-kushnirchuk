# 🏠 Module 2 — House Prices: предобработка и регрессия

**Автор:** Кушнирчук Д.  
**Группа:** АСОиУбз-23-1  
**Дата:** 2026-12-10  
**Ноутбук:** [`notebook.ipynb`](./notebook.ipynb)

## 📊 Результаты

| Модель | RMSE (log) | MAE (log) | R² | RMSE ($) | MAE ($) | Время, с |
|--------|-----------|-----------|-----|---------|---------|----------|
| Lasso | 0.1144 | 0.0808 | 0.9224 | $19,305 | $13,724 | 24.97 |
| ElasticNet | 0.1152 | 0.0818 | 0.9212 | $19,316 | $13,906 | 22.39 |
| Gradient Boosting | 0.1201 | 0.0836 | 0.9145 | $20,091 | $14,381 | 3.07 |
| Ridge | 0.1233 | 0.0871 | 0.9098 | $21,338 | $14,991 | 0.24 |
| Linear Regression | 0.1316 | 0.0914 | 0.8972 | $21,997 | $15,456 | 0.05 |

**Лучшая модель:** Lasso, R² = **0.9224**, RMSE = **$19,305**.

Гиперпараметры подобраны `GridSearchCV` (5-fold CV):
- Ridge: `alpha=300.0`;
- Lasso: `alpha=0.003`;
- ElasticNet: `alpha=0.01`, `l1_ratio=0.5`.

Lasso обнулил 139 из 236 признаков, оставив 97 значимых.

## 🔍 Ключевые выводы EDA

- `SalePrice` имеет правое смещение (skew ≈ 1.88); после `log1p` skew ≈ 0.12.
- 19 столбцов с пропусками; большинство означает «объекта нет» (бассейн, гараж, подвал).
- Удалены 2 доменных выброса (`GrLivArea > 4000` и `SalePrice < $300 000`).
- Созданы `TotalSF`, `TotalBath`, `TotalPorch`, `HouseAge`, `RemodAge`,
  `HasPool`, `HasGarage`, `Has2ndFloor`, `HasFireplace`, `OverallQual_TotalSF`.
- Сильнейшие признаки: `OverallQual`, `GrLivArea`, `TotalSF`, `GarageCars`, `Neighborhood`.

## 📁 Структура

```text
module-2-house-prices/
├── README.md
├── notebook.ipynb
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── house_prices_info.md
├── models/
│   ├── lr_model.pkl
│   ├── ridge_model.pkl
│   ├── lasso_model.pkl
│   ├── enet_model.pkl
│   ├── gb_model.pkl
│   ├── best_model.pkl
│   ├── scaler.pkl
│   ├── preprocessor.pkl
│   ├── feature_cols.json
│   └── metrics.json
├── examples/
│   ├── eda_plots.png
│   ├── target_transform.png
│   ├── residuals.png
│   ├── predictions_scatter.png
│   └── feature_importance.png
└── requirements.txt
```

## 🚀 Быстрый старт

```python
import joblib, json, numpy as np, requests
from io import BytesIO

BASE = "https://github.com/DimitriyImpact/ml-course-kushnirchuk/raw/main/module-2-house-prices"
model = joblib.load(BytesIO(requests.get(f"{BASE}/models/lasso_model.pkl").content))
scaler = joblib.load(BytesIO(requests.get(f"{BASE}/models/scaler.pkl").content))
prep = joblib.load(BytesIO(requests.get(f"{BASE}/models/preprocessor.pkl").content))
features = requests.get(f"{BASE}/models/feature_cols.json").json()
```

Полный пример — `predict_price()` в разделе 9 ноутбука.

## 📦 Данные

House Prices — Advanced Regression Techniques: 1460 объектов в train,
1459 в test, 79 признаков. Подробное описание — в
[`data/house_prices_info.md`](./data/house_prices_info.md).

## ▶️ Запуск

```bash
cd module-2-house-prices
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```
