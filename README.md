# МАИ · Python · Лабораторная работа № 4

**Алгоритмический мини-пакет.** Два варианта алгоритма Евклида, стабильные
сортировки вставками и слиянием, поиск по рангу, стек и эксперимент на пяти
типах входа. [Отчёт](report.pdf) и [исходные замеры](benchmark.md).

[Установка и примеры](lab04/README.md) · [Исходники](lab04/src/) · [Тесты](lab04/tests/) · [Отчёт](lab04/report.pdf)

## Проверка

```bash
cd lab04
uv sync --locked --no-editable --python 3.12
source .venv/bin/activate
python -m pytest
ruff check .
mypy src tests
```
