video_downloader/
├── core/          # логика скачивания (самое важное)
├── services/      # адаптеры под платформы
├── utils/         # вспомогательные вещи
├── cli/           # консольный интерфейс (первый этап)
├── gui/           # графический интерфейс (второй этап)
└── main.py        # универсальная точка входа проекта


К чему стремимся

video_downloader/
├── core/
│   ├── __init__.py
│   ├── downloader.py
│   └── platform_detector.py
├── services/
│   ├── __init__.py
│   ├── youtube_service.py
│   ├── vk_service.py
│   ├── rutube_service.py
│   └── dzen_service.py
├── utils/
│   ├── __init__.py
│   ├── logger.py
│   └── helpers.py
├── cli/
│   ├── __init__.py
│   └── cli_main.py
├── gui/
│   ├── __init__.py
│   └── gui_main.py
├── main.py
└── requirements.txt



################   НАЧАЛО

python3 -m venv venv


################    GIT

# Создать dev от main
git checkout main
git pull
git checkout -b dev
git push -u origin dev

# Создать feature-ветку
git checkout dev
git pull
git checkout -b feature/alex

# Добавить изменения
git add .
git commit -m "feat: описание"

# Пушить feature
git push -u origin feature/alex

# Обновить dev перед созданием feature
git checkout dev
git pull

# Слить dev в main (только после теста)
git checkout main
git pull
git merge dev
git push
