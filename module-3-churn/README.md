# 📉 Module 3 — Customer Churn: Ансамблевые методы

**Автор:** Стрельцова В.И., АСОиУбз-23-1  
**Дата:** 2026-12-11

## 📊 Результаты

| Модель | Accuracy | Precision | Recall | F1 | ROC-AUC | Время |
|--------|----------|-----------|--------|-----|---------|-------|
| Random Forest | 0.760 | 0.535 | 0.743 | 0.622 | 0.839 | 0.679 сек |
| XGBoost | 0.761 | 0.538 | 0.695 | 0.607 | 0.828 | 0.546 сек |
| LightGBM | 0.759 | 0.533 | 0.751 | 0.624 | 0.838 | 0.193 сек |
| CatBoost | 0.749 | 0.519 | 0.743 | 0.611 | 0.841 | 0.991 сек |
| **LightGBM (Optuna)** | **0.744** | **0.511** | **0.810** | **0.627** | **0.847** | **31 сек** |

## 🚀 Быстрый старт

```python
import joblib
import requests
from io import BytesIO

BASE_URL = "https://raw.githubusercontent.com/Cutekiwi-kiwi/ml-course-Streltsova/main/module-3-churn"
model = joblib.load(BytesIO(requests.get(f"{BASE_URL}/models/best_model.pkl").content))
```