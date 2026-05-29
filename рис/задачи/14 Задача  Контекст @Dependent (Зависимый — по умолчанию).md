## ASCII-UML @Dependent внедрение

```
┌─────────────────┐         ┌─────────────────┐
│ RequestClient   │         │ SessionClient   │
│ @RequestScoped  │         │ @SessionScoped  │
├─────────────────┤         ├─────────────────┤
│ @Inject         │         │ @Inject         │
│ RandomGenerator │         │ RandomGenerator │
│   genA          │         │   genB          │
│ (1 на запрос)   │         │ (1 на сессию)   │
└────────┬────────┘         └────────┬────────┘
         │                         │
         ▼                         ▼
┌─────────────────┐         ┌─────────────────┐
│ @Dependent      │         │ @Dependent      │
│ RandomGenerator │         │ RandomGenerator │
│ @PostConstruct  │         │ @PostConstruct  │
│  "создан"       │         │  "создан"       │
│ (живёт пока     │         │ (живёт пока     │
│  клиент жив)    │         │  клиент жив)    │
└─────────────────┘         └─────────────────┘
```

## Таблица: жизненный цикл @Dependent

| Клиент | Когда создаётся @Dependent | Когда уничтожается |
|--------|---------------------------|-------------------|
| **@RequestScoped** | При создании RequestScoped-бина | Вместе с ним, по завершении запроса |
| **@SessionScoped** | При создании SessionScoped-бина | Вместе с ним, по таймауту/invalidation сессии |

## Алгоритм

```
Нужно создать вспомогательный @Dependent бин?
        │
        ▼
┌─────────────────────┐
│ 1. Класс без scope│
│    или @Dependent │ → по умолчанию @Dependent
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 2. @PostConstruct   │
│    для наблюдения   │
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 3. @Inject в        │
│    @RequestScoped   │ → жизнь = 1 запрос
└─────────────────────┘
        │
        ▼
┌─────────────────────┐
│ 4. @Inject в        │
│    @SessionScoped   │ → жизнь = 1 сессия
└─────────────────────┘
```

## Java-код

```java
import jakarta.enterprise.context.Dependent;
import jakarta.annotation.PostConstruct;
import jakarta.annotation.PreDestroy;
import java.util.Random;

// ============================================================
// 1. @Dependent бин (по умолчанию, если scope не указан)
// ============================================================
@Dependent
public class RandomGenerator {

    private Random random;

    @PostConstruct
    public void init() {
        // Вызывается каждый раз при создании экземпляра
        this.random = new Random();
        System.out.println("RandomGenerator создан");
    }

    public int next() {
        return random.nextInt(100);
    }

    @PreDestroy
    public void destroy() {
        System.out.println("RandomGenerator уничтожен");
    }
}

// ============================================================
// 2. @RequestScoped клиент
// ============================================================
import jakarta.enterprise.context.RequestScoped;
import jakarta.inject.Inject;

@RequestScoped
public class RequestClient {

    @Inject
    private RandomGenerator generator; // Новый экземпляр на каждый запрос

    public int getNumber() {
        return generator.next();
    }
}

// ============================================================
// 3. @SessionScoped клиент
// ============================================================
import jakarta.enterprise.context.SessionScoped;
import jakarta.inject.Inject;
import java.io.Serializable;

@SessionScoped
public class SessionClient implements Serializable {

    @Inject
    private RandomGenerator generator; // Один экземпляр на всю сессию

    public int getNumber() {
        return generator.next();
    }
}
```

## Пояснения

**Жизненный цикл при внедрении в @RequestScoped** — `RandomGenerator` создаётся в момент создания `RequestClient` (при каждом HTTP-запросе). `@PostConstruct` срабатывает один раз на запрос. Бин уничтожается вместе с `RequestClient` при завершении запроса. Каждый запрос получает новый `RandomGenerator`.

**Жизненный цикл при внедрении в @SessionScoped** — `RandomGenerator` создаётся один раз при создании `SessionClient` (при первом обращении в рамках сессии). `@PostConstruct` срабатывает один раз на сессию. Бин живёт всё время сессии и уничтожается вместе с `SessionClient` при её завершении.

**Client Proxy для @Dependent** — CDI-контейнер **не создаёт** клиентский прокси для `@Dependent` бинов. Внедряется прямая ссылка на реальный экземпляр. Это отличается от `@RequestScoped`, `@SessionScoped`, `@ApplicationScoped`, где контейнер внедряет прокси-объект, откладывающий разрешение контекста до вызова метода.

**Влияние на производительность** — отсутствие прокси даёт меньший overhead на вызовы методов: нет перехвата и делегирования через прокси-объект. Вызовы проходят напрямую к экземпляру.

**Влияние на полиморфизм** — без прокси нет ленивой инициализации контекста и невозможно разрешить циклические зависимости между `@Dependent` бинами. Если `A` зависит от `B`, а `B` от `A`, CDI не сможет создать ни один из них, потому что оба требуют готового экземпляра друг друга на этапе конструирования. В нормальных скоупах прокси разрывает цикл, позволяя внедрить неинициализированную заглушку.