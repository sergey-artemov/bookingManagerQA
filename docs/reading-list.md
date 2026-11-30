# Reading List: инструменты тестирования учебного проекта

Справочник по документации и литературе для проекта **bookingManagerQA**.
Обновлено: 2026-11-30.

---

## JUnit 5

### Документация
- **JUnit 5 User Guide** — главный документ: https://docs.junit.org/current/user-guide/
  - Разделы к первому прочтению: Writing Tests (жизненный цикл, `@Nested`, `@DisplayName`),
    Running Tests, Parameterized Tests
  - Аннотации-шпаргалка: `@BeforeEach`/`@AfterEach` — на каждый тест,
    `@BeforeAll`/`@AfterAll` — на класс (методы статические),
    `@Nested` — группировка сценариев, `@Timeout` — лимит времени
- **Javadoc** — https://junit.org/junit5/docs/current/api/

### Литература
- **JUnit in Action, 3rd edition** (Catalin Tudose, Manning) — системная книга про JUnit 5.
  Для справочной работы хватает официального User Guide.

---

## REST Assured

### Документация
- **Официальный сайт** — https://rest-assured.io/docs (разделы Usage, Logging, Configuration)
- Ключевые разделы: Request Data (спеки, параметры, тело), Verifying Responses (jsonPath, headers)
- **GitHub wiki** — https://github.com/rest-assured/rest-assured/wiki

### К чему стремиться в проекте
- **RequestSpecification / ResponseSpecification** — общие baseUri, заголовки и типовые
  проверки в спеках вместо повторения в каждом тесте.

### Литература
- **Testing APIs with REST Assured** (Babatunde Adeoye, Manning) — систематичное изложение
  API-тестирования на RestAssured. Опционально: API библиотеки стабилен, официального
  гайда обычно достаточно.

---

## Playwright (Java)

### Документация
- **Официальная документация** — https://playwright.dev/java/
  - Getting started, API Reference
  - Гайды: Auto-waiting, Locators, Screenshots, Video, Trace Viewer
- **Javadoc** — https://playwright.dev/java/docs/api/class-playwright
- Базовые концепции (locators, assertions, auto-wait) описаны на примере TypeScript,
  но переносятся на Java один в один — отличается только синтаксис.

### Литература
- Книг по Playwright для Java пока нет. Практический справочник — API Reference и javadoc
  классов `Page`, `Locator`, `BrowserContext`.

---

## Selenide / Selenium

**Selenide — надстройка над Selenium WebDriver.** Читать в основном Selenide;
Selenium — по мере необходимости, как справочник низкого уровня.

### Selenide
- **Официальная документация** — https://selenide.org/documentation.html
  (API компактный: классы `Selenide`, `SelenideElement`, `Condition`, `Selectors`, `Configuration`)
- **Selenide GitBook** — учебник проекта: https://selenide.gitbook.io/
- **Javadoc** — https://ru.selenide.org/javadoc
- Справочник по Conditions (`visible`, `text`, `attribute` + коллекционные `size`, `texts`) —
  самый частый источник при написании `shouldBe` / `shouldHave`

### Selenium
- **Официальная документация** — https://www.selenium.dev/documentation/
  - Нужна для: сложные локаторы `By`, cookies, окна, протокольные возможности

### Литература
- Книга А. Соницына о Selenide — есть, но GitBook покрывает больше и бесплатен.

---

## Allure (в проекте: Allure 3)

- **Документация Allure 3** — https://allurereport.org/docs/
  - Конфигурация (`allurerc.yaml`): https://allurereport.org/docs/v3/configure/
  - Навигация и groupBy: https://allurereport.org/docs/v3/navigation/
  - История прогонов и ретраи: https://allurereport.org/docs/history-and-retries/
  - Окружения (Environments): https://allurereport.org/docs/environments/
- Адаптеры для Java: `allure-jupiter`, `allure-rest-assured`, `allure-selenide`,
  `allure-playwright` — README на GitHub allure-framework/allure3

---

## Общие книги по тестированию

- **xUnit Test Patterns** (Gerard Meszaros) — паттерны тестирования: fixtures, test doubles,
  подготовка данных. Тяжёлая, но справочная — читать выборочно.
- **Testcontainers для Java** — https://java.testcontainers.org/
  (в проекте PostgreSQL поднимается в контейнере; гайд по JDBC-модулю: переиспользование
  контейнеров, lifecycle)

---

## Практический вывод

Для справочной работы книги почти бесполезны: API всех инструментов стабилен и хорошо
описан в официальных гайдах — поиск по документации быстрее листания книги.
Книги имеют смысл один раз, для системы в голове; дальше — гайды и javadoc.
