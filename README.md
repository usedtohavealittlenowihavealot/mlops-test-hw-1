# MNIST Inference

HTTP-сервис Open Inference Protocol v2 для классификации рукописных цифр. ONNX-граф MNIST-12 выполняется на CPU через ONNX ReferenceEvaluator. Модель физически включена в образ, поэтому после скачивания образа сервер запускается без сети.

## Запуск

```bash
docker build -t mnist-inference:local .
docker run --rm --cpus 4 --memory 16g -p 127.0.0.1:8080:8080 mnist-inference:local
```

В другом терминале:

```bash
curl -fsS http://127.0.0.1:8080/v2/models/mnist-12
curl -fsS -H 'Content-Type: application/json' \
  --data-binary @examples/digit-7.json \
  http://127.0.0.1:8080/v2/models/mnist-12/infer
python3 tools/verify.py
```

## API

| Метод | Путь |
| --- | --- |
| GET | `/v2` |
| GET | `/v2/health/live` |
| GET | `/v2/health/ready` |
| GET | `/v2/models/{name}` |
| GET | `/v2/models/{name}/ready` |
| POST | `/v2/models/{name}/infer` |

Для маршрутов модели также доступна форма `/v2/models/{name}/versions/1` с теми же суффиксами. Метаданные указывают версию модели, имена, типы и формы тензоров.

| Тензор | Тип | Форма |
| --- | --- | --- |
| `image` | FP32 | `[1, 1, 28, 28]` |
| `class_id` | INT64 | `[1]` |
| `probabilities` | FP32 | `[1, 10]` |

Пиксели передаются плоским массивом из 784 чисел или вложенным массивом формы `[1,1,28,28]`. Фон чёрный, штрихи светлые. Конечные значения FP32 приводятся к диапазону `[0,1]`. Выходные вероятности идут от класса 0 до 9. Запрос может указать нужные выходы в `outputs` и идентификатор для ответа в `id`. Ошибки используют объект `{"error":"…"}`.

Переменная `MODEL_NAME` определяет имя в API. `MODEL_PATH` указывает на файл ONNX. `APP_VERSION` определяет версию сервиса в `GET /v2`. Сервер принимает запросы после загрузки и прогрева модели.

## Проверка и поставка

```bash
./tools/container_check.sh mnist-inference:local 1.0.0
```

Проверка запускает образ с файловой системой только для чтения и отключённой сетью. Workflow проверяет обе архитектуры Linux и по тегу `vX.Y.Z` публикует образ в GHCR. Релизная проверка скачивает образ по digest без учётных данных, проверяет размер и SPDX SBOM обеих архитектур и прикладывает нагрузочный отчёт.

[Нагрузочный отчёт](docs/load-report.md) · [Источник модели и контрольная сумма](models/NOTICE.md) · [Open Inference Protocol](https://github.com/kserve/open-inference-protocol/blob/main/specification/protocol/inference_rest.md)
