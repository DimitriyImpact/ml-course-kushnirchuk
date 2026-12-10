# Titanic — описание датасета

**Источник:** [Kaggle — Titanic: Machine Learning from Disaster](https://www.kaggle.com/c/titanic)

## Размеры

| Выборка | Строк | Столбцов |
|---|---|---|
| train | 891 | 12 |
| test | 418 | 11 |

## Столбцы

| Столбец | Тип | Описание | Пропуски |
|---|---|---|---|
| `PassengerId` | int64 | ID пассажира | 0 |
| `Survived` | int64 | **Целевая:** 0 — погиб, 1 — выжил | 0 |
| `Pclass` | int64 | Класс билета (1/2/3) | 0 |
| `Name` | object | Имя | 0 |
| `Sex` | object | Пол | 0 |
| `Age` | float64 | Возраст | 177 |
| `SibSp` | int64 | Братья/сёстры и супруг(а) | 0 |
| `Ticket` | object | Номер билета | 0 |
| `Fare` | float64 | Стоимость билета | 0 |
| `Cabin` | object | Каюта | 687 |
| `Embarked` | object | Порт посадки (C/Q/S) | 2 |

## Пропуски в train

| Столбец | Пропусков | Доля |
|---|---|---|
| `Cabin` | 687 | 77.10% |
| `Age` | 177 | 19.87% |
| `Embarked` | 2 | 0.22% |

**Стратегия:**
- `Age` — медиана по группе `Pclass + Sex`, остаток — общая медиана;
- `Embarked` — мода (`S`);
- `Cabin` — удалён (77% пропусков, восстановление невозможно).

## Целевая переменная

| Класс | Количество | Доля |
|---|---|---|
| 0 — не выжил | 549 | 61.62% |
| 1 — выжил | 342 | 38.38% |

## Признаки после Feature Engineering

- `Family_Size = SibSp + Parch + 1`;
- `Is_Alone = (Family_Size == 1)`;
- `Age_Group` — бины 0–12, 12–18, 18–35, 35–60, 60+;
- `Fare_per_Person = Fare / Family_Size`;
- `Sex_Encoded` — LabelEncoder (`female=0`, `male=1`);
- `Embarked_Q`, `Embarked_S` — One-Hot (C — базовая категория).

## Итоговый вектор признаков

`Pclass, Sex_Encoded, Age, SibSp, Parch, Fare, Family_Size, Is_Alone,
Age_Group, Fare_per_Person, Embarked_Q, Embarked_S` — 12 признаков.
