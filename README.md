# Laboratory work IV

[![CI](https://github.com/georgij5920/lab04/actions/workflows/ci.yml/badge.svg)](https://github.com/georgij5920/lab04/actions/workflows/ci.yml)

## Задание

Настроить систему непрерывной интеграции для библиотек и приложений из предыдущей лабораторной работы.

В этой версии используется GitHub Actions:

- Linux-сборка с компиляторами `gcc` и `clang`;
- Windows-сборка с MSVC.

## Сборка локально

```bash
cmake -S . -B _build -DCMAKE_INSTALL_PREFIX=_install
cmake --build _build
cmake --build _build --target install
```

Для Windows с multi-config генератором можно использовать:

```bash
cmake -S . -B _build -DCMAKE_INSTALL_PREFIX=_install
cmake --build _build --config Debug
cmake --build _build --target install --config Debug
```

## Структура проекта

- `formatter_lib` — статическая библиотека `formatter`;
- `formatter_ex_lib` — статическая библиотека `formatter_ex`, использующая `formatter`;
- `solver_lib` — статическая библиотека `solver_lib`;
- `hello_world_application` — приложение, использующее `formatter_ex`;
- `solver_application` — приложение, использующее `formatter_ex` и `solver_lib`.

## Отчет

Выполнена настройка CI через GitHub Actions:

1. Добавлен workflow `.github/workflows/ci.yml`.
2. Для Linux настроена матрица компиляторов `gcc` и `clang`.
3. Для Windows настроена сборка через MSVC на `windows-latest`.
4. В workflow выполняются этапы configure, build и install.
5. В `README.md` добавлен badge для репозитория `georgij5920/lab04`.
