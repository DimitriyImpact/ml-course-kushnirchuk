# 📉 Module 3 — Customer Churn: ансамблевые методы

**Автор:** Кушнирчук Д.  
**Группа:** АСОиУбз-23-1  
**Дата:** 2026-12-10  
**Ноутбук:** [`notebook.ipynb`](./notebook.ipynb)

## 📊 Результаты

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC | Время, с |
|--------|----------|-----------|--------|-----|---------|----------|
| Random Forest | 0.7729 | 0.5556 | 0.7219 | 0.6279 | 0.8409 | 1.61 |
| CatBoost | 0.7594 | 0.5332 | 0.7513 | 0.6238 | 0.8375 | 1.25 |
| LightGBM | 0.7658 | 0.5433 | 0.7380 | 0.6259 | 0.8354 | 0.25 |
| XGBoost | 0.7637 | 0.5414 | 0.7166 | 0.6168 | 0.8342 | 0.54 |
| **LightGBM (Optuna)** | 0.7445 | 0.5119 | 0.8021 | 0.6250 | **0.8465** | 0.19 |

**Лучшая модель:** LightGBM после Optuna, ROC-AUC = **0.8465**
(baseline LightGBM 0.8354, прирост +0.0111).

**Лучшие параметры Optuna:**
`n_estimators=350`,
`num_leaves=95`,
`max_depth=3`,
`learning_rate=0.0195`,
`subsample=0.523`,
`colsample_bytree=0.663`.

## 🔍 Ключевые инсайты

- **Contract** — главный драйвер: месячный контракт 42.7% оттока, годовой
  11.3%, двухлетний 2.8%.
- **tenure**: первые 6–12 месяцев — самый рискованный период.
- **MonthlyCharges**: высокие платежи повышают риск.
- **InternetService = Fiber optic**: 41.9% оттока против 19.0% у DSL.
- **Electronic check**: 45.3% оттока; автоплатежи снижают риск.
- Отсутствие **OnlineSecurity** и **TechSupport** повышает вероятность ухода.
- SHAP подтверждает эти выводы и объясняет каждого клиента локально
  (`shap_waterfall.png` для клиента с риском 95.3%).

## 💼 Бизнес-рекомендации

1. Стимулировать переход на годовой/двухлетний контракт.
2. Усилить онбординг в первые 6 месяцев.
3. Предлагать пакет OnlineSecurity + TechSupport.
4. Проверить ценность и качество Fiber optic.
5. Стимулировать автоплатёж вместо electronic check.

## 📁 Структура

```text
module-3-churn/
├── README.md
├── notebook.ipynb
├── data/
│   ├── telco_churn.csv
│   └── churn_info.md
├── models/
│   ├── rf_model.pkl
│   ├── xgb_model.pkl
│   ├── lgbm_model.pkl
│   ├── cat_model.pkl
│   ├── best_model.pkl
│   ├── scaler.pkl
│   ├── label_encoders.pkl
│   ├── feature_cols.json
│   └── metrics.json
├── examples/
│   ├── eda_plots.png
│   ├── confusion_matrix.png
│   ├── confusion_matrix_best.png
│   ├── roc_curves.png
│   ├── feature_importance.png
│   ├── shap_summary.png
│   ├── shap_bar.png
│   ├── shap_waterfall.png
│   └── shap_dependence.png
└── requirements.txt
```

## 🚀 Быстрый старт

```python
import joblib, json, requests
from io import BytesIO

BASE = "https://github.com/DimitriyImpact/ml-course-kushnirchuk/raw/main/module-3-churn"
model = joblib.load(BytesIO(requests.get(f"{BASE}/models/best_model.pkl").content))
features = requests.get(f"{BASE}/models/feature_cols.json").json()
encoders = joblib.load(BytesIO(requests.get(f"{BASE}/models/label_encoders.pkl").content))
```

Полный пример — в разделе 12 ноутбука.

## 📦 Данные

Telco Customer Churn: 7043 клиента, 21 столбец, доля оттока 26.54%.
Подробное описание — в [`data/churn_info.md`](./data/churn_info.md).

## ▶️ Запуск

```bash
cd module-3-churn
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```
