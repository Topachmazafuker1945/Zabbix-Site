# 📊 Zabbix Monitoring Dashboard

![Version](https://img.shields.io/badge/version-beta%200.2.0-blue.svg)
![Status](https://img.shields.io/badge/status-active-success.svg)
![License](https://img.shields.io/badge/license-MIT-green.svg)

Кастомный веб-дашборд для визуализации метрик сервера и веб-сервера, получаемых через **Zabbix API**. Проект разработан в рамках курсовой работы и представляет собой связку Zabbix (Docker) + Python (мост) + Apache2 (Frontend).

## 🚀 Основные возможности

*   **Сбор данных в реальном времени:** Python-скрипт опрашивает Zabbix API и забирает последние значения метрик (CPU, RAM, Uptime, Сеть).
*   **Современный UI:** Адаптивный дизайн с использованием Glassmorphism (эффект матового стекла), пульсирующих индикаторов статуса и градиентов.
*   **Визуализация:** Интерактивные графики на базе библиотеки **Chart.js** (круговые диаграммы и столбцы).
*   **Автообновление:** Данные на сайте обновляются каждые 30 секунд без перезагрузки страницы (AJAX/Fetch).
*   **Безопасность:** Передача данных между Python и Apache защищена токеном авторизации.

## 🛠️ Стек технологий

*   **Backend:** Python 3, Flask, `requests`, `zabbix_utils`
*   **Frontend:** HTML5, CSS3 (Flexbox, CSS Grid, Glassmorphism), Vanilla JavaScript, Chart.js
*   **Мониторинг:** Zabbix 7.0 (в Docker), Zabbix Agent
*   **Веб-сервер:** Apache2, mod_proxy
*   **Инфраструктура:** Docker, Docker Compose, Ubuntu 26.04

## 📂 Структура проекта

```text
├── /var/www/html/          # Корень веб-сервера Apache2
│   ├── index.html          # Главная страница дашборда
│   ├── style.css           # Стили (темная тема, стекло, адаптив)
│   ├── app.js              # Логика загрузки JSON и рендера графиков
│   └── data/               
│       └── metrics.json    # Файл, куда Python складывает метрики (генерируется автоматически)
├── /opt/zabbix-bridge/     # Директория Python-скриптов
│   └── push_metrics.py     # Скрипт-курьер (Zabbix API -> Apache2)
└── /opt/zabbix-docker/     # Директория с docker-compose.yml для Zabbix
