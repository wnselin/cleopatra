# Клиника «Клеопатра» - лендинг

[English](README.md) | [Русский](README.ru.md) | [Español](README.es.md)

![GitHub Pages](https://img.shields.io/github/deployments/wnselin/cleopatra/github-pages?label=GitHub%20Pages)
![License](https://img.shields.io/github/license/wnselin/cleopatra)
![Release](https://img.shields.io/github/v/release/wnselin/cleopatra)

Чистый и быстрый лендинг клиники красоты и здоровья «Клеопатра» (Старый Оскол и Орёл). Только HTML и CSS, без сборки, без JavaScript-фреймворков и зависимостей.

**Сайт:** https://wnselin.github.io/cleopatra/

## Особенности

- Авторский векторный логотип: лотос, соединенный с линией пульса, нарисован в SVG
- Многослойный фон в медицинском стиле: мягкий градиент и деликатный паттерн из крестов, анимированная линия пульса в главном экране
- Inline SVG-иконки в едином штриховом стиле, нарисованные вручную (без эмодзи)
- Редакционный список услуг вместо сетки одинаковых карточек
- SEO-оптимизация: meta description, canonical, Open Graph и Twitter-карточки со сгенерированным превью, структурированные данные JSON-LD (`MedicalClinic`), `robots.txt` и `sitemap.xml`
- Оформленная страница `404.html` (GitHub Pages подхватывает ее автоматически)
- Набор фавиконов: SVG, ICO, PNG-фолбэк и Apple touch icon
- Адаптивная верстка, липкая шапка, поддержка `prefers-reduced-motion`
- Контакты - заглушки: перед реальным использованием подставьте настоящие данные

## Структура проекта

```
cleopatra/
├── index.html              # Главная страница
├── 404.html                # Страница ошибки 404
├── style.css               # Все стили
├── robots.txt              # Правила для поисковых роботов
├── sitemap.xml             # Карта сайта
├── assets/
│   ├── logo-mark.svg       # Знак логотипа (лотос + пульс)
│   ├── logo.svg            # Полный логотип с надписью
│   ├── favicon.svg         # Векторный фавикон
│   ├── favicon.ico         # Фавикон для старых браузеров (16/32/48)
│   ├── favicon-32.png      # PNG-фолбэк
│   ├── apple-touch-icon.png
│   ├── og-image.png        # Превью для соцсетей (1200x630)
│   └── bg-pattern.svg      # Фоновый паттерн из крестов
└── .github/workflows/
    └── deploy.yml          # Деплой на GitHub Pages
```

## Локальный запуск

Инструменты сборки не нужны. Откройте `index.html` в браузере или поднимите локальный сервер:

```bash
python3 -m http.server 8080
# затем откройте http://localhost:8080
```

## Деплой

Каждый push в ветку `main` запускает workflow GitHub Actions, который публикует сайт на GitHub Pages. Для форка: Settings репозитория -> Pages -> Source: "GitHub Actions".

## Перед запуском в продакшен

1. Замените заглушки телефонов (`tel:#`, `+7 (XXX) XXX-XX-XX`) реальными номерами.
2. Замените заглушки адресов («ул. Улица») реальными адресами.
3. Укажите настоящую ссылку на Telegram.
4. Обновите canonical, Open Graph URL, `robots.txt` и `sitemap.xml`, если используете свой домен.
5. Соответственно обновите блок JSON-LD в `index.html`.

## Лицензия

[MIT](LICENSE) - Copyright (c) 2026 wnselin