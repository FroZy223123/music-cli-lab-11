# Структура веток лабораторной работы №11

Все ветки созданы от исходного состояния проекта ЛР №10 и последовательно влиты в `main` отдельными merge-коммитами.

| Ветка | Назначение | Основной коммит |
|---|---|---|
| `main` | Итоговая версия проекта ЛР №11 | Содержит все изменения |
| `fix/debugging` | Исправление путей входного и выходного JSON по умолчанию | `fix: align CLI defaults with project data files` |
| `feat/logging` | Журналирование декораторов и шагов pipeline, настройка уровней логов | `feat: add structured logging to decorators and pipeline` |
| `test/logging` | Автоматические тесты журналирования | `test: cover decorator and pipeline logging` |
| `docs/profiling` | README, отчёты по отладке и профилированию, `.gitignore` | `docs: add lab 11 reports and project instructions` |

## Проверка истории

```bash
git branch -a
git log --oneline --graph --decorate --all
```
