# Функции потерь в Computer Vision

Сравнительный разбор функций потерь для детекции объектов и metric learning:
реализация с нуля на NumPy и визуализация их поведения.

## Что сделано
- Реализованы Focal Loss, Smooth L1, IoU/GIoU Loss, Contrastive и Triplet Loss
  по материалам статей [названия статей]
- Для каждой функции построены графики при разных гиперпараметрах (γ, margin)
  и разобрано, какую проблему обучения она решает
- Показано, почему IoU Loss даёт нестабильный сигнал при отсутствии пересечения
  боксов, а GIoU Loss сохраняет градиент

## Содержание
| Функция | Задача |
|---|---|
| Focal Loss | детекция объектов, дисбаланс классов |
| Smooth L1 | регрессия координат bounding box |
| IoU / GIoU Loss | детекция объектов |
| Contrastive, Triplet Loss | распознавание лиц, metric learning |

## Стек
Python, NumPy, Matplotlib

## Как запустить
    pip install -r requirements.txt
Откройте `loss_functions.ipynb` в Jupyter или Google Colab и выполните ячейки сверху вниз.
