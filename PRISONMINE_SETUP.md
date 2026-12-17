# PrisonMine PreStarter

Это изменённая ветка `rust/5.7.x` официального LauncherPrestarter. В окне 512×300 используются чёрный фон, неоново-жёлтый знак и реальный прогресс загрузки Java.

## Сборка на Windows

Нужны Node.js 22+, Rust stable и Visual Studio 2022 с компонентом «Разработка классических приложений на C++» (MSVC и Windows SDK).

Откройте PowerShell в папке проекта:

```powershell
npm install
npm run check
npm exec tauri build
```

Итоговый файл: `src-tauri/target/release/Prestarter.exe`. Если имя отличается, возьмите exe из этой папки и назовите `Prestarter.exe`.

Можно загрузить эту папку в свой репозиторий GitHub: workflow `.github/workflows/build-windows.yml` соберёт и прикрепит `Prestarter.exe` как артефакт запуска Actions.

## Подключение к LaunchServer

Файл `Prestarter.exe` должен находиться в рабочей папке LaunchServer, обычно `/app/data/Prestarter.exe` в контейнере. Для LauncherDockered из папки с `docker-compose.yml`:

```bash
docker compose cp Prestarter.exe gravitlauncher:/app/data/Prestarter.exe
echo "modules load Prestarter" | docker compose exec -T gravitlauncher socat UNIX-CONNECT:control-file -
```

После загрузки модуля перезапустите LaunchServer и выполните `build`. Если модуль уже был загружен, достаточно заменить `Prestarter.exe` и выполнить `build`. Готовый клиентский exe появится в `updates`. Проверьте путь к рабочей папке через `docker compose exec gravitlauncher pwd`, если он отличается от `/app/data`.

Если контейнер ещё не запускается из-за отсутствующей папки `/root/LauncherDockered/launcher`, сначала восстановите корректный путь volume в Docker-конфигурации: до запуска LaunchServer встроить PreStarter нельзя.

## Файлы дизайна

- `src/App.svelte` — экран и обработка событий.
- `static/prisonmine-logo.svg` — редактируемый логотип.
- `static/prisonmine-logo.png` — прозрачный PNG 1024×1024.
- `src-tauri/icons/icon.ico` — иконка Windows.
- `src-tauri/tauri.conf.json` — заголовок и параметры окна.

Окно без скачивания Java обычно открывается только на короткое время. Для просмотра макета в браузере выполните `npm run dev`: в этом режиме показаны демонстрационные 68%.
