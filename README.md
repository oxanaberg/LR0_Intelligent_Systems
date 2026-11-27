# ЛР0 — Воспроизводимый эксперимент: подбор гиперпараметров нейросети

Лабораторная работа по дисциплине «Интеллектуальные системы».

Проект предназначен для обучения нейронной сети, исследования воспроизводимости результатов, подбора гиперпараметров с помощью Optuna и регистрации экспериментов в MLflow.

Названия классов и методы сохранены:

`DigitMLP` → `DigitsData` → `Trainer` → `Results` → `Experiment`.

## Среда выполнения

- Операционная система: macOS.
- Архитектура: Apple Silicon (ARM64).
- Среда разработки: PyCharm.
- Python: 3.12.16.
- PyTorch: 2.14.1.
- Scikit-learn: 1.9.1.
- Optuna: 5.0.0.
- MLflow: 3.17.2.
- Устройство для обучения: CPU.

## Установка и настройка (macOS)

### 1. Установка Python

Установить Python 3.12 с помощью Homebrew:

```bash
brew install python@3.12
```

Проверить версию:

```bash
/opt/homebrew/bin/python3.12 --version
```

### 2. Создание виртуального окружения

Перейти в каталог проекта:

```bash
cd ~/Documents/1Laba_is-main
```

Создать виртуальное окружение:

```bash
/opt/homebrew/bin/python3.12 -m venv .venv
```

Активировать окружение:

```bash
source .venv/bin/activate
```

Обновить pip:

```bash
python -m pip install --upgrade pip
```

### 3. Установка зависимостей

Исходный файл `requirements.txt` сохраняется без изменений.

Библиотека `pywin32` предназначена для Windows и не используется при установке зависимостей на macOS.

Создать временный список зависимостей с корректной кодировкой и без `pywin32`:

```bash
python -c 'from pathlib import Path; p = Path("requirements.txt"); b = p.read_bytes(); s = b.decode("utf-16" if b.startswith((b"\xff\xfe", b"\xfe\xff")) else "utf-8-sig"); print("\n".join(x for x in s.splitlines() if not x.lower().startswith("pywin32==")))' > /tmp/lr0_requirements_mac.txt
```

Установить библиотеки:

```bash
python -m pip install -r /tmp/lr0_requirements_mac.txt
```

Проверить зависимости:

```bash
python -m pip check
```

Проверить версии основных библиотек:

```bash
python -c "import torch, sklearn, optuna, mlflow; print('PyTorch:', torch.__version__); print('Scikit-learn:', sklearn.__version__); print('Optuna:', optuna.__version__); print('MLflow:', mlflow.__version__)"
```

### 4. Настройка Git

Если проект скачан в виде ZIP-архива и не содержит Git-репозитория, выполнить:

```bash
git init
echo ".idea/" >> .git/info/exclude
git add .
git commit -m "Initial project"
```

Проверить состояние репозитория:

```bash
git status
```

Перед итоговыми экспериментами рабочее дерево Git должно быть чистым.

## Проведение экспериментов

Перед проведением экспериментов необходимо заполнить файл `hypothesis.md`, указав прогноз разброса точности, ожидаемого улучшения после подбора гиперпараметров и переноса результата на новые seed и тестовую выборку.

Прогноз необходимо зафиксировать до проведения соответствующих экспериментов.

Сохранить код и гипотезу в Git:

```bash
git add .
git commit -m "Prepare experiments for LR0"
```

### Эксперимент 1. Повторяемость и разброс

Выполнить два запуска базовой конфигурации с одинаковым seed:

```bash
python train.py --config configs/base.yaml --seed 0
python train.py --config configs/base.yaml --seed 0
```

Сравнить полученные результаты.

Выполнить серию запусков с seed от 1 до 5:

```bash
for seed in 1 2 3 4 5; do
    python train.py --config configs/base.yaml --seed "$seed"
done
```

Определить минимальную, медианную и максимальную точность на валидационной выборке.

Сравнить предсказания моделей, обученных с различными seed.

### Эксперимент 2. Поиск гиперпараметров

Выполнить первые 10 испытаний Optuna:

```bash
python optimize.py --target 10
```

Продолжить поиск до 40 испытаний:

```bash
python optimize.py --target 40
```

Результаты поиска сохраняются в базе `optuna.db`.

Лучшая конфигурация сохраняется в `configs/best.yaml`.

Зафиксировать лучшую конфигурацию:

```bash
git add configs/best.yaml
git commit -m "Lock best config"
```

### Эксперимент 3. Честное сравнение

Выполнить финальные запуски:

```bash
python run_final.py
```

Выполняются 10 запусков: базовая и лучшая конфигурации с seed от 101 до 105.

Тестовая выборка используется только на данном этапе.

### Формирование отчёта

```bash
python make_report.py
```

Отчёт формируется на основе полученных результатов экспериментов.

## Результаты выполнения

- `runs/<run_id>/` — конфигурация, метаданные, история обучения, предсказания и итоговые метрики.
- `optuna.db` — результаты 40 испытаний, включая COMPLETE, PRUNED и FAIL.
- `mlflow.db` и `mlartifacts/` — параметры, метрики и артефакты экспериментов.
- `configs/best.yaml` — лучшая конфигурация.
- `report/LR0_report.docx` — черновик отчёта.
- `report/*.csv` — таблицы результатов.
- `report/optuna_accuracy.png` — график точности.
- `report/optuna_importance.png` — график важности гиперпараметров.

## Просмотр результатов в MLflow

Запустить локальный сервер:

```bash
mlflow server --backend-store-uri sqlite:///mlflow.db
```

Открыть в браузере:

http://127.0.0.1:5000

Выбрать эксперимент **Model training**.

Для остановки сервера нажать `Ctrl + C` в терминале.

## Методические замечания

Файл `history.csv` содержит `epoch_time`, поэтому два запуска с одинаковым seed могут совпадать по значениям ошибок и точности, но различаться по времени выполнения.

После прерывания поиска его можно продолжить командой:

```bash
python optimize.py --target 40
```

При возобновлении поиска TPE не гарантируется та же последовательность предложений гиперпараметров, что при непрерывном запуске.

Все результаты отчёта должны соответствовать фактически проведённым экспериментам.

## Сохранение результатов

После завершения экспериментов сохранить исходный код, лучшую конфигурацию и отчёт в Git:

```bash
git add .
git commit -m "Finish LR0 with final results and report"
```

Каталоги запусков, виртуальное окружение и базы данных SQLite исключены из Git.

Артефакты экспериментов и базы данных необходимо предоставить отдельно либо выгрузить результаты в CSV.

Отправка проекта на GitHub выполняется после подключения собственного удалённого репозитория.