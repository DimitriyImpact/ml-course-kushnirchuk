# 🚢 Module 1 — Titanic: EDA + бинарная классификация

**Автор:** Кушнирчук Д.  
**Группа:** АСОиУбз-23-1  
**Дата:** 2026-12-10  
**Ноутбук:** [`notebook.ipynb`](./notebook.ipynb)

## 📊 Результаты

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC | Время, с |
|--------|----------|-----------|--------|-----|---------|----------|
| Logistic Regression | 0.8212 | 0.7846 | 0.7391 | 0.7612 | 0.8535 | 0.017 |
| Decision Tree | 0.7989 | 0.7705 | 0.6812 | 0.7231 | 0.8043 | 0.000 |
| MLP (нейросеть) | 0.8156 | 0.8214 | 0.6667 | 0.7360 | 0.8456 | 0.364 |

**Лучшая модель:** Logistic Regression, ROC-AUC = **0.8535**.

Помимо двух обязательных моделей (Logistic Regression и Decision Tree)
обучена **MLP-нейросеть** `12 → 32 → 16 → 1` с ReLU, Adam и early stopping.
Нейросеть показала ROC-AUC 0.8456 — близко к
логистической регрессии, но не лучше неё: на 891 объекте преимущество
глубоких моделей невелико.

## 🔍 Ключевые выводы EDA

- Женщины выживали в 74.2% случаев, мужчины — в 18.9%.
- 1-й класс: 63.0%, 3-й класс: 24.2%.
- Пропуски: `Cabin` 77% (удалён), `Age` 20% (медиана по `Pclass + Sex`), `Embarked` 0.2% (мода).
- Созданы признаки `Family_Size`, `Is_Alone`, `Age_Group`, `Fare_per_Person`.

## 📁 Структура

```text
module-1-titanic/
├── README.md
├── notebook.ipynb
├── data/
│   ├── train.csv
│   ├── test.csv
│   └── titanic_info.md
├── models/
│   ├── lr_model.pkl
│   ├── dt_model.pkl
│   ├── nn_model.pkl
│   ├── scaler.pkl
│   ├── le_sex.pkl
│   ├── feature_cols.json
│   └── metrics.json
├── examples/
│   ├── eda_plots.png
│   ├── confusion_matrices.png
│   ├── roc_curves.png
│   ├── feature_importance.png
│   └── nn_training.png
└── requirements.txt
```

## 🚀 Быстрый старт

```python
import joblib, json, requests
from io import BytesIO

BASE = "https://github.com/DimitriyImpact/ml-course-kushnirchuk/raw/main/module-1-titanic"
model = joblib.load(BytesIO(requests.get(f"{BASE}/models/lr_model.pkl").content))
scaler = joblib.load(BytesIO(requests.get(f"{BASE}/models/scaler.pkl").content))
features = requests.get(f"{BASE}/models/feature_cols.json").json()
```

Полный пример инференса — в разделе 11 ноутбука (`predict_passenger`).

## 📦 Данные

Titanic — Machine Learning from Disaster: 891 объект в train, 418 в test,
12 столбцов. Подробное описание — в [`data/titanic_info.md`](./data/titanic_info.md).

## ▶️ Запуск

```bash
cd module-1-titanic
pip install -r requirements.txt
jupyter notebook notebook.ipynb
```
