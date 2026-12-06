# Sentiment Classification on IMDB Reviews

Проект по классификации тональности отзывов на фильмы (позитивный / негативный).

## Данные
IMDB (stanfordnlp/imdb, Hugging Face): 25 000 отзывов для обучения
и 25 000 для теста, классы сбалансированы.

## Метод
- **Baseline:** TF-IDF (униграммы и биграммы) + логистическая регрессия.
- **Планируется:** дообучение DistilBERT и сравнение с baseline.

## Результаты
| Модель | Accuracy |
|---|---|
| TF-IDF + LogReg | 0.89 |
| DistilBERT | в работе |

## Анализ ошибок baseline
- Имена собственные: модель связывает имена актёров с тональностью.
- Сарказм: позитивные слова в негативном смысле.
- Смешанные оценки: похвала режиссёру и критика актёра в одном отзыве.

## Запуск
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install datasets scikit-learn ipykernel
Затем открыть notebooks/01_baseline.ipynb.