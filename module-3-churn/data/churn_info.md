# Telco Customer Churn — описание датасета

**Источник:** [Kaggle — Telco Customer Churn](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)

## Размеры

| Показатель | Значение |
|---|---|
| Строк | 7043 |
| Столбцов | 21 |
| Признаков | 19 (+ `customerID` + `Churn`) |
| Числовых | 3 (`tenure`, `MonthlyCharges`, `TotalCharges`) |
| Категориальных | 16 |

## Столбцы

| Столбец | Тип |
|---|---|
| `customerID` | object |
| `gender` | object |
| `SeniorCitizen` | int64 |
| `Partner` | object |
| `Dependents` | object |
| `tenure` | int64 |
| `PhoneService` | object |
| `MultipleLines` | object |
| `InternetService` | object |
| `OnlineSecurity` | object |
| `OnlineBackup` | object |
| `DeviceProtection` | object |
| `TechSupport` | object |
| `StreamingTV` | object |
| `StreamingMovies` | object |
| `Contract` | object |
| `PaperlessBilling` | object |
| `PaymentMethod` | object |
| `MonthlyCharges` | float64 |
| `TotalCharges` | float64 |
| `Churn` | object |

## Пропуски

| Столбец | Пропусков | Доля |
|---|---|---|
| `TotalCharges` | 11 | 0.156% |

`TotalCharges` хранится строкой; пробелы превращаются в NaN через
`pd.to_numeric(errors="coerce")` и заполняются медианой.

## Целевая переменная `Churn`

| Класс | Количество | Доля |
|---|---|---|
| No — остался | 5174 | 73.46% |
| Yes — ушёл | 1869 | 26.54% |

## Отток по сегментам

**По типу контракта:**

| Контракт | Доля ушедших |
|---|---|
| Month-to-month | 42.71% |
| One year | 11.27% |
| Two year | 2.83% |

**По типу интернета:**

| Интернет | Доля ушедших |
|---|---|
| DSL | 18.96% |
| Fiber optic | 41.89% |
| No | 7.40% |

**По способу оплаты:**

| Оплата | Доля ушедших |
|---|---|
| Bank transfer (automatic) | 16.71% |
| Credit card (automatic) | 15.24% |
| Electronic check | 45.29% |
| Mailed check | 19.11% |

## Feature Engineering

- `TenureYears = tenure / 12`;
- `AvgMonthlyCharge = TotalCharges / (tenure + 1)`;
- `IsNewClient = (tenure <= 6)`;
- `NumServices` — количество подключённых услуг (из 8 бинарных признаков).

## Кодирование

- `Churn`: Yes=1, No=0;
- 15 категориальных признаков — `LabelEncoder`, словарь сохранён в
  `models/label_encoders.pkl`;
- `StandardScaler` обучен на всех 23 признаках и сохранён как артефакт; деревья обучаются на исходных шкалах.

Итоговый вектор: 23 признака.
