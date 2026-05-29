## ASCII-UML жизненный цикл @RequestScoped

```
HTTP Request 1          HTTP Request 2          HTTP Request 3
     │                       │                       │
     ▼                       ▼                       ▼
┌─────────┐            ┌─────────┐            ┌─────────┐
│Servlet  │            │Servlet  │            │Servlet  │
│@Inject  │            │@Inject  │            │@Inject  │
│ Counter │            │ Counter │            │ Counter │
│  #1     │            │  #2     │            │  #3     │
│count=0  │            │count=0  │            │count=0  │
│inc→1    │            │inc→1    │            │inc→1    │
│inc→2    │            │inc→2    │            │inc→2    │
└─────────┘            └─────────┘            └─────────┘
  @PreDestroy             @PreDestroy             @PreDestroy
```

## Таблица: фазы жизненного цикла @RequestScoped

| Фаза | Когда происходит | Аннотация |
|------|------------------|-----------|
| Создание экземпляра | При первом обращении к бину в рамках HTTP-запроса | — |
| Инъекция зависимостей | Сразу после создания | — |
| Инициализация | После инъекции, перед первым вызовом | `@PostConstruct` |
| Использование | В течение обработки запроса | — |
| Уничтожение | После завершения запроса, перед деактивацией контекста | `@PreDestroy` |

## Алгоритм работы счётчика

```
Новый HTTP-запрос?
        │
        ▼
┌─────────────────────┐
│ 1. Активировать     │
│    RequestContext   │
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 2. Создать бин      │
│    (count = 0)      │
│    + @PostConstruct │
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 3. Servlet вызывает │
│    increment()      │ → count увеличивается
│    в рамках запроса │
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 4. Ответ отправлен  │
│    @PreDestroy      │
│    RequestContext   │
│    деактивирован    │
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 5. Следующий запрос │
│    → Новый бин      │ → count снова 0
└─────────────────────┘
```

## Java-код

```java
import jakarta.enterprise.context.RequestScoped;
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import jakarta.inject.Inject;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;

// ============================================================
// 1. CDI-бин: счётчик кликов в рамках одного запроса
// ============================================================
@RequestScoped
public class ClickCounter {

    private int count;

    @PostConstruct
    public void init() {
        // Вызывается после создания экземпляра и инъекции зависимостей
        this.count = 0;
    }

    public void increment() {
        count++;
    }

    public int getCount() {
        return count;
    }

    @PreDestroy
    public void destroy() {
        // Вызывается перед уничтожением экземпляра по завершении запроса
    }
}

// ============================================================
// 2. Сервлет: инжектит бин и использует его
// ============================================================
@WebServlet("/counter")
public class CounterServlet extends HttpServlet {

    @Inject
    private ClickCounter counter;

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        counter.increment();
        counter.increment();

        resp.getWriter().write("Count: " + counter.getCount());
    }
}
```

## Пояснения

**Поведение при обновлении страницы** — каждый HTTP-запрос (F5) создаёт новый `RequestContext`. Контейнер создаёт новый экземпляр `ClickCounter`, поле `count` инициализируется в `0`. Два вызова `increment()` внутри `doGet()` увеличивают счётчик до `2`. Ответ отправляется клиенту. После этого контекст запроса завершается, вызывается `@PreDestroy`, и экземпляр уничтожается. При следующем запросе процесс повторяется с чистого листа — снова `count = 0`, снова `2`.

**Жизненный цикл @RequestScoped** — привязан к HTTP-запросу. Экземпляр создаётся при первом разрешении зависимости в рамках запроса (или при старте запроса, если есть наблюдатели событий). `@PostConstruct` вызывается сразу после инъекции и перед первым бизнес-вызовом. Бин живёт до тех пор, пока обрабатывается запрос. `@PreDestroy` вызывается после того, как ответ клиенту отправлен (response committed), но перед деактивацией CDI-контекста запроса и освобождением ресурсов. Это гарантирует, что бин доступен на протяжении всей обработки запроса, включая фильтры и перехватчики, но не переживает её.