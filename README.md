# Привет, я Максим.

### QA Automation Engineer (Python)

Проектирую и поддерживаю фреймворки автоматизации тестирования для API и UI. 

**Автоматизация и тестирование:**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Requests](https://img.shields.io/badge/Requests-2A2A2A?style=for-the-badge&logo=python&logoColor=white)
![Selenium](https://img.shields.io/badge/Selenium-43B02A?style=for-the-badge&logo=selenium&logoColor=white)
![Selenoid](https://img.shields.io/badge/Selenoid-1A2B34?style=for-the-badge&logo=docker&logoColor=white)
![Allure](https://img.shields.io/badge/Allure_Report-FF5722?style=for-the-badge&logo=qameta&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)

**Бэкенд и базы данных:**

![FastAPI](https://img.shields.io/badge/FastAPI-005571?style=for-the-badge&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white)
![Alembic](https://img.shields.io/badge/Alembic-6B4226?style=for-the-badge&logo=python&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-00000F?style=for-the-badge&logo=mysql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge&logo=postgresql&logoColor=white)

---

### Что я умею на практике

Здесь собраны реализованные мной фреймворки и кейсы, демонстрирующие мой подход к тестированию, архитектуре и CI/CD:

*   **[ss_sdet_api](https://github.com/chajancode/ss_sdet_api)** — **Разработка API-фреймворка с нуля**.
    *   Слоистая архитектура (Client -> Service -> Repository -> DAO).
    *   Строгая типизация(без # type: ignore не обошлось:)): дженерик-обертки для ответов и валидация через Pydantic.
    *   **Тестирование самого фреймворка**: юнит-тесты с Fake/Spy объектами (проверка логики без реальной сети и БД).
    *   Сверка результатов API с реальным состоянием БД через DB-API и генерация данных (factory_boy).

*   **[ss_sdet_ui](https://github.com/chajancode/ss_sdet_ui)** — **Построение UI-автоматизации и CI/CD**. 
    *   Page Object Model с четким контрактом (разделение методов-действий и методов-проверок).
    *   Кросс-браузерное тестирование (Chrome, Firefox) через Selenoid/Grid, запуск в Docker.
    *   **Настройка Jenkins**: параллельный прогон (`pytest-xdist`), ретраи и **Allure-отчеты** (с шагами, Epic/Feature/Story, автоскриншотами при падении) с отправкой на email.
    *   Кастомный механизм Soft-asserts (`BatchAssert`) и **защита кредов от утечки в логи через `SecretStr`**.

*   **[ss_sdet_ft](https://github.com/chajancode/ss_sdet_ft)** — **Тест-дизайн и анализ требований**. 
    *   Проектирование тест-кейсов (граничные значения, позитив/негатив).
    *   Написание структурированных баг-репортов и планов тестирования.

---

### Обо мне

*   **Бэкграунд:** До перехода в IT 15 лет проработал в строительстве (из них 8 лет руководил командой) и профессионально занимался музыкальной звукорежиссурой(занимаюсь и по сей день на интересных проектах).
*   **Понимание бэкенда:** Есть опыт проектной разработки бэкенда на FastAPI (SQLAlchemy async, Alembic, JWT). Поэтому понимаю как работают системы под капотом.
*   **Цель:** Ищу команду, где смогу применять свои навыки в обеспеченим качества и развивать тестовую инфраструктуру.
*   В свободное время занимаюсь музыкой (DJ-инг более 20 лет).

---

### Как со мной связаться

*   **Telegram:** [@твой_ник_в_тг](https://t.me/chajanfntst)
*   **Email:** `chajancode@gmail.com`
