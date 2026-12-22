# code/python — Python-порт канонической Julia-суиты

Python-порт `code/ab_cloud_full.jl` (33 412 строк Julia, 39 тестов ×
2 прохода) в одном файле: `ab_cloud_full.py` (numpy/scipy/mpmath).

## Содержимое

| Файл | Назначение |
|---|---|
| `ab_cloud_full.py` | Собранный монолит-порт; CLI `--test/--profile/--lang` |
| `abpy_parts/` | Девять исходных фрагментов, из которых собирается монолит (см. [`abpy_parts/README.md`](abpy_parts/README.md)) |
| `build_port.sh` | Склейка фрагментов → `ab_cloud_full.py` + py_compile |
| `compare_v19.py` | Сверка цифр порта с каноническим Julia-прогоном v19 |
| `PORT_STATUS.md` | Статус порта, вердикты всех 39 тестов, история прогонов |
| `PARITY_TABLE.txt`, `LEDGER.txt` | Таблица паритета Julia↔Python и журнал результатов |
| `run_full_staged.log`, `run_ledger_refresh.sh` | Лог полного прогона и скрипт обновления LEDGER |

## Быстрый старт

```bash
python3 ab_cloud_full.py --test 1,2        # экспресс-прогон тестов 1–2
python3 ab_cloud_full.py --test all        # полный two-pass протокол
python3 ab_cloud_full.py --help             # все флаги CLI
```

Вердикты тестов и паритет с v19: [`PORT_STATUS.md`](PORT_STATUS.md).
