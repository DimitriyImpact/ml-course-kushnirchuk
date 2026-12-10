# House Prices — описание датасета

**Источник:** [Kaggle — House Prices: Advanced Regression Techniques](https://www.kaggle.com/c/house-prices-advanced-regression-techniques)

## Размеры

| Выборка | Строк | Столбцов |
|---|---|---|
| train | 1460 | 81 |
| test | 1459 | 80 |

## Целевая переменная `SalePrice`

| Показатель | Значение |
|---|---|
| Среднее | $180,921 |
| Медиана | $163,000 |
| Стандартное отклонение | $79,443 |
| Минимум | $34,900 |
| Максимум | $755,000 |
| Асимметрия (skew) | 1.883 |
| Эксцесс | 6.536 |

Из-за skew ≈ 1.88 применяется `log1p(SalePrice)`.
После преобразования skew ≈ 0.12.

## Пропуски (топ-20)

| Столбец | Пропусков | Доля |
|---|---|---|
| `PoolQC` | 1453 | 99.52% |
| `MiscFeature` | 1406 | 96.30% |
| `Alley` | 1369 | 93.77% |
| `Fence` | 1179 | 80.75% |
| `MasVnrType` | 872 | 59.73% |
| `FireplaceQu` | 690 | 47.26% |
| `LotFrontage` | 259 | 17.74% |
| `GarageType` | 81 | 5.55% |
| `GarageYrBlt` | 81 | 5.55% |
| `GarageFinish` | 81 | 5.55% |
| `GarageQual` | 81 | 5.55% |
| `GarageCond` | 81 | 5.55% |
| `BsmtExposure` | 38 | 2.60% |
| `BsmtFinType2` | 38 | 2.60% |
| `BsmtQual` | 37 | 2.53% |
| `BsmtCond` | 37 | 2.53% |
| `BsmtFinType1` | 37 | 2.53% |
| `MasVnrArea` | 8 | 0.55% |
| `Electrical` | 1 | 0.07% |

**Типы пропусков:**
1. **«Объекта нет»** — `PoolQC`, `MiscFeature`, `Alley`, `Fence`, `FireplaceQu`,
   `Garage*`, `Bsmt*`, `MasVnrType` → `"None"` или `0`.
2. **Случайные** — `LotFrontage` → медиана по `Neighborhood`.
3. **Остальные** — медиана (числовые) / мода (категориальные).

## Топ-10 корреляций с `SalePrice`

| Признак | Корреляция |
|---|---|
| `OverallQual` | 0.791 |
| `GrLivArea` | 0.709 |
| `GarageCars` | 0.640 |
| `GarageArea` | 0.623 |
| `TotalBsmtSF` | 0.614 |
| `1stFlrSF` | 0.606 |
| `FullBath` | 0.561 |
| `TotRmsAbvGrd` | 0.534 |
| `YearBuilt` | 0.523 |
| `YearRemodAdd` | 0.507 |

## Feature Engineering

- `TotalSF = TotalBsmtSF + 1stFlrSF + 2ndFlrSF`;
- `TotalFinSF = GrLivArea + TotalBsmtSF`;
- `TotalBath = FullBath + 0.5·HalfBath + BsmtFullBath + 0.5·BsmtHalfBath`;
- `TotalPorch = OpenPorchSF + EnclosedPorch + 3SsnPorch + ScreenPorch`;
- `HouseAge = YrSold - YearBuilt`;
- `RemodAge = YrSold - YearRemodAdd`;
- `HasPool`, `HasGarage`, `Has2ndFloor`, `HasFireplace`;
- `OverallQual_TotalSF = OverallQual × TotalSF`, `OverallQual_sq`.

## Кодирование

- порядковые (`ExterQual`, `BsmtQual`, `KitchenQual`, ...) — ручной маппинг
  `None=0, Po=1, Fa=2, TA=3, Gd=4, Ex=5`;
- номинальные — One-Hot (`pd.get_dummies`), выравнивание по train.

После кодирования получается 236 признаков.
