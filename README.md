<img width="1201" height="376" alt="image" src="https://github.com/user-attachments/assets/b802a08a-5a71-4602-b15a-3eceab84ed91" /><p align="center">
  <img src="banner.svg?v=2" alt="Cassandra Banner" width="100%">
</p>


### 👋 Привет, я Евгений. Рад, что ты заглянул.
---
## 🖥️ Мой путь в IT: от Junior Support до Архитектора систем автоматизации

*   🎧 **Год 2021–2022: Junior Support**
    Вошёл в IT. Научился понимать, как пользователи ломают системы, и развил эмпатию к конечному клиенту.
    
*   🛡️ **Год 2022–2023: Support / VIP Support (Финтех)**
    Решал самые сложные инциденты. Понял, как работает бизнес изнутри и почему баги в проде стоят миллионы.
    
*   🧪 **Год 2023–2025: Manual QA ➡️ Cross-functional Team Lead**
      Перешёл в QA. Выстроил процессы тестирования и возглавил кросс-функциональную команду. Понял, *что* и *зачем* нужно тестировать на уровне всего продукта.
    
*   🤖 **Год 2025 — настоящее время: SDET / Архитектор фреймворков**
    Погружение в автоматизацию. Проектирую архитектуру фреймворков с нуля, выстраиваю инфраструктуру и CI/CD. Понял, как превратить тестирование в инженерную дисциплину.

---
## 🏛️ Архитектурная философия: SDPO

**SDPO (Scenario-Driven Page Object)** — мой авторский подход к архитектуре автотестов. Я разработал его, чтобы превратить хаотичное написание скриптов в предсказуемую инженерную дисциплину. 

Его 5 главных принципов:

1. **Явность вместо магии.** Тесты читаются как документация. Никаких скрытых зависимостей и «черных ящиков» в фикстурах — каждый шаг понятен.
2. **Визуальный AAA.** Строгая структура `Arrange ➡️ Act ➡️ Assert`. Суть теста и его результат считываются за 3 секунды.
3. **Инкапсуляция «Как», а не «Что».** Локаторы, клики, URL и ожидания в большей степени скрыты в Page Object. На поверхности остается чистый бизнес-сценарий, но мы сохраняем прагматичность и не боимся опуститься на уровень ниже, если это оправдано задачей.
4. **Гарантированная чистота.** `try/finally` и `safe_teardown`. Тесты никогда не оставляют мусор в базе или среде, потому что мы уважаем коллег и CI-пайплайн.
5. **Код для людей.** Понятные имена, эмодзи-маркеры и docstring. Автотест — это *executable documentation*, которая понятна джуну, аналитику и мне самому через полгода.

---

## 🛰️ Флагманский проект: Cassandra Framework

**Cassandra Framework** — архитектурный фреймворк априорной оценки планетарных систем, независимый R&D-проект.

Цель — не просто написать код, а **понять систему изнутри**. Пройдя через каждую роль, я лучше понимаю, как принимаются решения на разных этапах, где возникают узкие места и как выстроить процесс так, чтобы качество закладывалось с самого начала.

В рамках проекта я закрываю полный цикл разработки продукта (Full-cycle):

*   📊 **Product Manager:** Формирование видения продукта, приоритизация задач, определение целевой аудитории и бизнес-целей.
*   🔍 **Аналитик:** Проектирование бизнес-логики, пользовательских сценариев и функциональных требований.
*   🏛️ **Архитектор:** Проектирование структуры системы, выбор технологического стека и паттернов проектирования (SDPO, CAS).
*   🎨 **Frontend Developer:** Разработка интерфейса на чистом HTML/CSS/JS и создание космического UI/UX.
*   ⚙️ **Backend Developer:** Проектирование серверной логики, API-контрактов и структуры данных (запланировано в Roadmap).
*   🧪 **QA Engineer:** Разработка стратегии тестирования, создание тест-кейсов и контроль качества на всех этапах.
*   🤖 **AQA Engineer:** Автоматизация тестирования, разработка фреймворка и интеграция в CI/CD.
*   🛠 **DevOps & Infrastructure:** Сборка и настройка Ubuntu-сервера: подготовка изолированного окружения для запуска автотестов.

## 🔧 Чем я занимаюсь сейчас

На текущем месте работы закрываю полный цикл качества: от ручного исследования до инженерной автоматизации.

🔍 **QA Engineer**
Провожу функциональное и регрессионное тестирование. Нахожу и локализую баги до того, как они дойдут до пользователей.

🛠 **QA Automation / SDET**
* Выстроил процесс автоматизации с нуля: **250+ стабильных автотестов**, покрывающих критические бизнес-сценарии.
* Спроектировал архитектуру фреймворка для масштабируемости и переиспользования кода.
* Развернул выделенный тестовый сервер на Ubuntu и настроил инфраструктуру для параллельных запусков (Selenoid, Docker).
* Интегрировал автотесты в CI/CD пайплайны (Jenkins, GitLab CI), обеспечив непрерывную обратную связь от тестов.
  
**Итог:** Автоматизация стала фундаментом уверенности в каждом релизе, а время прогона регресса сократилось в разы.

---

## 🤝 С чем я приду в вашу команду

Я не просто ищу проект, я ищу задачи, где мой опыт принесет максимальную пользу. 

*   🏗 **Выстрою архитектуру автотестов.** Не просто «напишу скрипты», а создам масштабируемый фреймворк, который легко поддерживать и развивать.
*   ⚡️ **Ускорю обратную связь.** Настрою CI/CD, параллельные запуски и инфраструктуру, чтобы регресс прогонялся за минуты, а не часы.
*   🛡 **Сдвину качество влево (Shift Left).** Помогу команде находить и устранять риски еще на этапе требований, а не ловить их в проде.
*   🧠 **Принесу инженерную культуру.** Тестовый код будет таким же чистым, покрытым ревью и документированным, как и код самого продукта.

Создано Евгением и его белой кошечкой 🐈🤍

---

## 🛠 Технологический стек

### 🤖 Automation & Frameworks
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-2E8B57?style=for-the-badge&logo=pytest&logoColor=white)
![Selene](https://img.shields.io/badge/Selene-FF6B6B?style=for-the-badge&logo=selenium&logoColor=white)
![Selenoid](https://img.shields.io/badge/Selenoid-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Allure](https://img.shields.io/badge/Allure-EF5B0C?style=for-the-badge&logo=allure&logoColor=white)
![POM](https://img.shields.io/badge/Page_Object_Model-6C63FF?style=for-the-badge)
![SDPO](https://img.shields.io/badge/SDPO-9D4EDD?style=for-the-badge&logoColor=white)

### 🧪 Testing & QA
![UI Testing](https://img.shields.io/badge/UI_Testing-4CAF50?style=for-the-badge&logo=cypress&logoColor=white)
![Functional Testing](https://img.shields.io/badge/Functional_Testing-2196F3?style=for-the-badge&logo=testing-library&logoColor=white)
![Integration Testing](https://img.shields.io/badge/Integration_Testing-FF9800?style=for-the-badge&logo=testing-library&logoColor=white)
![Regression Testing](https://img.shields.io/badge/Regression_Testing-9C27B0?style=for-the-badge&logo=testing-library&logoColor=white)
![Edge Cases](https://img.shields.io/badge/Edge_Case_Analysis-F44336?style=for-the-badge&logo=bugcrowd&logoColor=white)
![REST API](https://img.shields.io/badge/REST_API-009688?style=for-the-badge&logo=rest-api&logoColor=white)
![DevTools](https://img.shields.io/badge/DevTools-424242?style=for-the-badge&logo=google-chrome&logoColor=white)

### 🗄️ Databases
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-336791?style=for-the-badge&logo=postgresql&logoColor=white)
![MS SQL Server](https://img.shields.io/badge/MS_SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white)
![Sybase](https://img.shields.io/badge/Sybase-005691?style=for-the-badge&logo=sap&logoColor=white)

### 🛠️ Infrastructure & DevOps
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitLab](https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=for-the-badge&logo=jenkins&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=for-the-badge&logo=grafana&logoColor=white)

### 📋 Tools & Collaboration
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)
![Swagger](https://img.shields.io/badge/Swagger-85EA2D?style=for-the-badge&logo=swagger&logoColor=black)
![Jira](https://img.shields.io/badge/Jira-0052CC?style=for-the-badge&logo=jira&logoColor=white)
![Confluence](https://img.shields.io/badge/Confluence-172B4D?style=for-the-badge&logo=confluence&logoColor=white)
![VS Code](https://img.shields.io/badge/VS_Code-007ACC?style=for-the-badge&logo=visualstudiocode&logoColor=white)

### 🎯 Methodology & Leadership
![Agile](https://img.shields.io/badge/Agile-0052CC?style=for-the-badge&logo=agile&logoColor=white)
![Code Review](https://img.shields.io/badge/Code_Review-6C63FF?style=for-the-badge&logo=github&logoColor=white)
![Mentoring](https://img.shields.io/badge/Mentoring-FF6B6B?style=for-the-badge&logo=google-classroom&logoColor=white)
![MSA](https://img.shields.io/badge/Microservices-FF6600?style=for-the-badge&logo=amazon-aws&logoColor=white)
