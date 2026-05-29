## ASCII-UML жизненный цикл @SessionScoped

```
Browser 1 (Session A)          Browser 2 (Session B)
       │                              │
       ▼                              ▼
┌─────────────┐                ┌─────────────┐
│  JSESSIONID │                │  JSESSIONID │
│   cookie    │                │   cookie    │
│  (id=abc)   │                │  (id=xyz)   │
└──────┬──────┘                └──────┬──────┘
       │                              │
       ▼                              ▼
┌─────────────┐                ┌─────────────┐
│ ThemeBean   │                │ ThemeBean   │
│ #1          │                │ #2          │
│ theme=light │◄── toggle ──►│ theme=light │
│ toggle ──►  │                │             │
│ theme=dark  │                │             │
└─────────────┘                └─────────────┘
  (живёт пока сессия активна)   (независимый экземпляр)
```

## Таблица: поведение темы в разных сценариях

| Сценарий | Сессия | Экземпляр бина | Тема |
|----------|--------|----------------|------|
| Первый заход в браузере | Новая | Создаётся | `light` |
| Обновление (F5) в том же браузере | Та же | Тот же | Сохраняется (`dark`/`light`) |
| Открытие в другом браузере | Новая | Новый | Сбрасывается на `light` |
| Закрытие/открытие браузера (cookie сохранился) | Та же | Тот же | Сохраняется |
| Таймаут сессии на сервере | Уничтожена | Уничтожен | Сбрасывается |

## Алгоритм жизненного цикла @SessionScoped

```
Новый пользователь зашёл в браузер?
        │
        ▼
┌─────────────────────┐
│ 1. Сервер создаёт   │
│    HTTP-сессию      │ → JSESSIONID в cookie
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 2. Активировать     │
│    SessionContext   │
│    + создать бин    │
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 3. @PostConstruct   │
│    theme = "light"  │
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 4. toggle() меняет  │
│    theme в рамках   │
│    сессии           │
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 5. Сессия истекла   │
│    или invalidate() │
│    → @PreDestroy    │
│    → бин уничтожен  │
└─────────────────────┘
```

## Java-код

```java
import jakarta.enterprise.context.SessionScoped;
import jakarta.annotation.PostConstruct;
import java.io.Serializable;

// ============================================================
// 1. CDI-бин: тема оформления в рамках сессии
// ============================================================
@SessionScoped
public class ThemeBean implements Serializable {

    private String theme;

    @PostConstruct
    public void init() {
        // По умолчанию светлая тема
        this.theme = "light";
    }

    // Переключение между light и dark
    public void toggle() {
        this.theme = theme.equals("light") ? "dark" : "light";
    }

    public String getTheme() {
        return theme;
    }
}

// ============================================================
// 2. Сервлет: использует бин из сессии
// ============================================================
import jakarta.inject.Inject;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;

@WebServlet("/theme")
public class ThemeServlet extends HttpServlet {

    @Inject
    private ThemeBean themeBean;

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        themeBean.toggle();
        resp.getWriter().write("Current theme: " + themeBean.getTheme());
    }
}
```

## Пояснения

**Поведение в том же браузере** — при повторном открытии или обновлении страницы браузер отправляет тот же `JSESSIONID` cookie. Сервер идентифицирует существующую HTTP-сессию и возвращает тот же экземпляр `ThemeBean`. Состояние темы сохраняется между запросами: если в прошлом запросе было переключено на `dark`, следующий запрос увидит `dark` и переключит на `light`.

**Поведение в другом браузере** — новый браузер не имеет cookie с `JSESSIONID`. Сервер создаёт новую сессию, CDI-контейнер создаёт новый экземпляр `ThemeBean`, `@PostConstruct` инициализирует `theme = "light"`. Тема сброшена, потому что сессии изолированы по клиентам.

**Почему `Serializable` обязателен для `@SessionScoped`** — HTTP-сессии могут быть сериализованы сервером приложений в нескольких сценариях: пассивация сессии при нехватке памяти (сохранение на диск с последующим восстановлением), репликация сессии в кластере (передача между узлами), сохранение состояния при перезапуске сервера. Если бин не реализует `Serializable`, контейнер не сможет сериализовать его состояние и выбросит исключение.

**Почему `@ApplicationScoped` не требует `Serializable`** — такой бин существует в единственном экземпляре на всё приложение и привязан к жизненному циклу приложения, а не к сессии. Контейнер никогда не сериализует его для пассивации сессии, потому что он не хранится в HTTP-сессии. При кластеризации `@ApplicationScoped` бины обычно реплицируются другими механизмами или являются локальными для каждого узла.