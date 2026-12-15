# Timestamp

Каркас приложения для учёта времени под Windows: одно окно Qt Quick
с начальным размером 620 × 620 логических единиц. Учёт времени пока не реализован.
Точка входа — [main.cpp](./main.cpp), окно — [Main.qml](./Main.qml) в модуле `Timestamp`.

## Зависимости

- Qt 6.9.3 для MSVC 2022 x64 с модулями Qt GUI, Qt QML и Qt Quick.
- Visual Studio 2022 или Build Tools с компонентами C++ и Windows SDK.
- CMake 3.31 или новее и Ninja.

## Конфигурация, сборка и запуск

Выполняйте команды из корня проекта в Developer PowerShell для VS 2022 (x64).
Для чистого клона используйте общий пресет `qt-debug`, заменив путь к Qt на свой:

```powershell
$qt = 'C:/Qt/6.9.3/msvc2022_64'
cmake --preset qt-debug "-DCMAKE_PREFIX_PATH=$qt"
cmake --build --preset qt-debug
$env:PATH = "$qt/bin;$env:PATH"
.\build\qt-debug\Timestamp.exe
```

В настроенной локальной копии путь к Qt задан в `CMakeUserPresets.json`.
Используйте `local-debug` и добавьте в `PATH` каталог `bin` той же установки Qt:

```powershell
cmake --preset local-debug
cmake --build --preset local-debug
$env:PATH = "C:/Qt693/6.9.3/msvc2022_64/bin;$env:PATH"
.\build\local-debug\Timestamp.exe
```
