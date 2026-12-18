# Максим Смирнов

Я студент Института искусственного интеллекта РТУ МИРЭА. Ищу стажировку или позицию **Middle Python / ML Engineer**. Мне интересно обучать модели и встраивать их в приложения, где человек видит результат и может понять, почему модель приняла такое решение.

## [Фишинг-щит](https://github.com/c0mrade120/phishing-shield)

Для курсовой работы я разработал локальную систему проверки сайтов и почты. Собрал данные, обучил модели для URL, веб-страниц и писем, связал Python-сервис с расширением Chrome и Edge.

В одном из экспериментов я сравнил модели при **1% ложных тревог**. На свежих фишинговых адресах CNN + BiLSTM показала полноту **83,9%**, а LightGBM — **71,9%**. Я выбрал нейросеть, экспортировал её в ONNX и проверил скорость на CPU.

[Как я обучал модель](https://github.com/c0mrade120/phishing-shield/blob/main/train_url.py) · [Как работает сервис](https://github.com/c0mrade120/phishing-shield/blob/main/server/app.py) · [Запуск примера](https://github.com/c0mrade120/phishing-shield#запуск-модели-без-почты-и-расширения)

## [Практики по машинному обучению](https://github.com/c0mrade120/mirea-ai-labs)

| Задача | Что я сделал |
|---|---|
| [Оптимизация CNN](https://github.com/c0mrade120/mirea-ai-labs/tree/main/compression) | Сравнил квантование, прунинг и дистилляцию. На Digits уменьшил размер модели на 65,83% с сохранением точности 98,52% |
| [Детекция объектов](https://github.com/c0mrade120/mirea-ai-labs/tree/main/vision/08-detection) | Проверил YOLOv8n и Faster R-CNN на одних кадрах COCO и разобрал, почему дообучение на небольшой выборке ухудшило результат |
| [Классификация текста](https://github.com/c0mrade120/mirea-ai-labs/tree/main/applied/emotions) | Сравнил TF-IDF, BiLSTM и трансформер. Связал классификатор эмоций с генерацией комментариев |
| [Классическое ML](https://github.com/c0mrade120/mirea-ai-labs/blob/main/ml/compare.py) | Написал скрипт для сравнения kNN, деревьев и ансамблей на повторных разбиениях данных |

В работе использую **Python, PyTorch, scikit-learn, NumPy, pandas, OpenCV, Transformers и ONNX Runtime**. Для браузерной части пишу на JavaScript.
