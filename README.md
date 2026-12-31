# Yolo-cs-t-st

Репозиторий содержит обученную модель YOLOv26n для обнаружения объектов в Counter-Strike 2.

## 📊 О модели

- **Датасет:** около 7 100 изображений с карт Dust2 и Mirage.
- **Формат кадров:** Full HD; соотношения сторон 16:9 и 4:3 представлены примерно поровну (50/50).
- **Архитектура:** YOLOv26n.
- **Классы детекции:**
  - `0` — T (террорист)
  - `1` — CT (спецназовец)
  - `2` — BOOM (бомба)

## 📦 Файлы моделей

| Файл | Назначение | Особенности |
|------|------------|-------------|
| [`cs2-yolov26n-t-st-boom.onnx`](cs2-yolov26n-t-st-boom.onnx) | Инференс через ONNX Runtime | Подходит для запуска на CPU; доступность ускорения на GPU зависит от выбранного провайдера выполнения. |
| [`cs2-yolov26n-t-st-boom.pt`](cs2-yolov26n-t-st-boom.pt) | Модель PyTorch для Ultralytics | Работает на CPU и GPU; для запуска на GPU укажите соответствующее устройство. |

## 🚀 Пример использования `.pt`

```python
from ultralytics import YOLO

model = YOLO("cs2-yolov26n-t-st-boom.pt")
results = model("image.jpg", device=0)  # device="cpu" для запуска на CPU
results[0].show()
```

## Авторы

- [@stalker99699](https://github.com/stalker99699)
- [@_Lavchuk_](https://github.com/_Lavchuk_)

Датасет: https://www.kaggle.com/datasets/stalker9969/yolo-cs2-t-st-boom

## 🎬 Демонстрация

[![Видео с демонстрацией работы](https://img.youtube.com/vi/KLf7_6daiEk/maxresdefault.jpg)](https://youtu.be/KLf7_6daiEk)

## Star History

<a href="https://www.star-history.com/?repos=stalker99699%2Fcs2-yolo-v26n-t-st-boom&type=date&legend=top">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/chart?repos=stalker99699%2Fcs2-yolo-v26n-t-st-boom&type=date&theme=dark&legend=top" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/chart?repos=stalker99699%2Fcs2-yolo-v26n-t-st-boom&type=date&legend=top" />
   <img alt="Star History Chart" src="https://api.star-history.com/chart?repos=stalker99699%2Fcs2-yolo-v26n-t-st-boom&type=date&legend=top" />
 </picture>
</a>
