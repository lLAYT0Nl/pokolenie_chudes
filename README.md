#pokolenie-chudes
ai-ppt-generator/
│
├── README.md                    # Документация проекта
├── .gitignore                   # Игнорируемые файлы
├── .env                         # Переменные окружения (токен API)
├── .env.example                 # Пример .env для клонирования
├── docker-compose.yml           # Docker-оркестрация
├── Dockerfile                   # Образ для контейнера
│
├── backend/                     # Серверная часть (FastAPI)
│   ├── __init__.py
│   ├── app.py                   # Главный файл приложения (роуты, API)
│   ├── config.py                # Конфигурация и переменные окружения
│   ├── llm.py                   # Запросы к LLM (Llama/Leopard)
│   ├── images.py                # Генерация изображений (SD/Yandex Art)
│   ├── safety.py                # Модерация контента
│   ├── requirements.txt         # Python-зависимости
│   │
│   ├── utils/                   # Утилиты
│   │   ├── __init__.py
│   │   ├── file_parser.py       # Парсинг PDF/DOCX/TXT
│   │   └── hash_utils.py        # Хеширование для кеша
│   │
│   └── pptx_service/            # Генерация PPTX
│       ├── __init__.py
│       ├── generator.py         # Основной генератор презентаций
│       ├── style_catalog.py     # Каталог стилей оформления
│       └── downloader.py        # Загрузка изображений
│
├── frontend/                    # Клиентская часть (HTML/CSS/JS)
│   ├── index.html               # Главный файл интерфейса
│   │
│   ├── assets/                  # Статические ресурсы
│   │   └── placeholder.png      # Заглушка для изображений
│   │
│   └── js/                      # JavaScript-файлы (опционально)
│       └── main.js              # Логика интерфейса (если вынесено)
│
├── tmp/                         # Временные файлы (игнорируется в git)
│   └── cache/                   # Кеш сгенерированных изображений
│
└── styles/                      # Пользовательские стили для PPTX (опционально)
    ├── corporate/
    ├── minimal/
    ├── creative/
    └── dark_mode/


Backend (Серверная часть)
Язык программирования: Python 3.
Веб-фреймворк: FastAPI (асинхронный фреймворк для создания API).
Валидация данных: Pydantic (модели BaseModel для строгой типизации запросов и ответов).
Сервер: Uvicorn (стандартный ASGI-сервер для FastAPI, указан в requirements.txt).
Конфигурация: python-dotenv (загрузка переменных окружения из .env).
2. Искусственный интеллект и Интеграции
LLM (Текстовая модель): Интеграция с внешним API (судя по config.py и llm.py, используется RT.ru AI API).
Модель: Qwen/Qwen2.5-72B-Instruct (настроено в конфиге).
Генерация изображений: Интеграция с сервисами Stable Diffusion или Yandex Art (через то же API RT.ru).
Клиент для запросов: httpx (асинхронный HTTP-клиент для общения с внешними API).
Токенизация: tiktoken (для подсчета и обрезки токенов перед отправкой в LLM).
3. Работа с файлами и документами
PDF: PyPDF2 или pdfplumber (извлечение текста из PDF-файлов).
Word: python-docx (извлечение текста из .docx).
Изображения: Pillow (PIL) (обработка, ресайз и сохранение картинок).
Генерация PPTX: python-pptx (создание файлов PowerPoint на основе сгенерированной структуры).
4. Frontend (Клиентская часть)
Технологии: HTML5, CSS3, Vanilla JavaScript.
Архитектура: Single Page Application (SPA) логика реализована внутри index.html и main.js без использования тяжелых фреймворков (React/Vue/Angular).
Стили: Кастомный CSS с использованием CSS-переменных (для темизации), Flexbox и Grid.
Взаимодействие: Использование Fetch API для общения с бэкендом, localStorage для автосохранения состояния презентации в браузере.
5. Инфраструктура и Утилиты
Логирование: Стандартный модуль logging.
Хеширование: hashlib (для кеширования изображений).
Работа с ОС: pathlib, os, tempfile (для управления файловой системой).

Работа создана для упрощения создания презентаций и автоматизации их создания

http://10.6.2.23:8000

https://docs.google.com/presentation/d/1ArLi7ZU4WsdErL1g-6OMgCpIwnTKXEi_/edit?usp=sharing&ouid=104783302745555605691&rtpof=true&sd=true
