## ASCII-UML @ApplicationScoped счётчик

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   Request 1     │     │   Request 2     │     │   Request 3     │
│  (User A)       │     │  (User B)       │     │  (User C)       │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 ▼
                    ┌─────────────────────┐
                    │  @ApplicationScoped │
                    │    ViewCounter      │
                    │  (единственный      │
                    │   экземпляр)        │
                    │  totalViews = 42    │
                    │  +1 ← +1 ← +1       │
                    └─────────────────────┘
```

## Таблица: характеристики @ApplicationScoped

| Характеристика             | Описание                                                |
| -------------------------- | ------------------------------------------------------- |
| **Количество экземпляров** | Ровно один на всё приложение                            |
| **Время жизни**            | С момента первого обращения (или старта) до undeploy    |
| **Доступность**            | Для всех пользователей, сессий и запросов               |
| **Потокобезопасность**     | Не гарантируется контейнером — обеспечивает разработчик |
| **Сериализация**           | Не требуется                                            |

## Алгоритм работы глобального счётчика

```
Старт приложения / первое обращение?
        │
        ▼
┌─────────────────────┐
│ 1. Создать бин      │
│    @ApplicationScoped│ → один экземпляр
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 2. @PostConstruct   │
│    totalViews = 0   │
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 3. Каждый запрос    │
│    вызывает         │
│    increment()      │ → AtomicInteger.incrementAndGet()
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 4. Счётчик растёт   │
│    глобально        │
│    для всех         │
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 5. Undeploy /       │
│    остановка        │
│    → @PreDestroy    │
└─────────────────────┘
```

## Java-код

```java
import jakarta.enterprise.context.ApplicationScoped;
import jakarta.annotation.PostConstruct;
import java.util.concurrent.atomic.AtomicInteger;

// ============================================================
// 1. Глобальный счётчик посещений
// ============================================================
@ApplicationScoped
public class ViewCounter {

    // AtomicInteger обеспечивает потокобезопасность без блокировок
    private AtomicInteger totalViews;

    @PostConstruct
    public void init() {
        this.totalViews = new AtomicInteger(0);
    }

    // Потокобезопасный инкремент
    public void incrementTotalViews() {
        totalViews.incrementAndGet();
    }

    public int getTotalViews() {
        return totalViews.get();
    }
}

// ============================================================
// 2. Сервлет: вызывает счётчик при каждом запросе
// ============================================================
import jakarta.inject.Inject;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.HttpServlet;
import jakarta.servlet.http.HttpServletRequest;
import jakarta.servlet.http.HttpServletResponse;
import java.io.IOException;

@WebServlet("/views")
public class ViewServlet extends HttpServlet {

    @Inject
    private ViewCounter viewCounter;

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        viewCounter.incrementTotalViews();
        resp.getWriter().write("Total views: " + viewCounter.getTotalViews());
    }
}
```

## Пояснения

**Поведение счётчика** — значение увеличивается при каждом HTTP-запросе к сервлету от любого пользователя и из любого браузера. Перезагрузка страницы, новая вкладка, новая сессия или другой клиент — всё это приводит к росту одного и того же числа, потому что экземпляр бина единственный и глобальный. Счётчик сбрасывается только при перезапуске или redeploy приложения.

**Потокобезопасность** — `AtomicInteger` использован вместо `int`, потому что один экземпляр обрабатывает запросы из множества потоков одновременно. `incrementAndGet()` выполняется атомарно на уровне процессора, исключая race condition без блокировки всего метода.

**Разница @ApplicationScoped (CDI) и @Singleton (EJB)** — оба гарантируют один экземпляр на приложение, но управление конкурентностью различается:

- **CDI @ApplicationScoped** — контейнер не управляет блокировками методов. Все потоки входят в бин одновременно, разработчик сам обеспечивает потокобезопасность (`AtomicInteger`, `synchronized`, `ReentrantLock`). Бин может создаваться лениво при первом обращении.

- **EJB @Singleton** — контейнер предоставляет декларативное управление конкурентностью через `@ConcurrencyManagement` и `@Lock(READ/WRITE)`. По умолчанию `@Lock(WRITE)` на каждом методе: потоки выполняются последовательно. Можно настроить `@AccessTimeout`, `@Startup` (eager инициализацию) и расписание. EJB-контейнер берёт на себя синхронизацию, но вносит overhead.