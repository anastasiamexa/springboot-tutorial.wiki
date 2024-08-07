# Defining Dependency Injection
**Dependency Injection (DI)** is a design pattern that allows an object’s dependencies to be injected rather than instantiated by the object itself. This promotes loose coupling and easier unit testing.

* **Inversion of Control (IoC):** DI is a form of IoC, where the control of object creation and management is transferred from the object itself to a container or framework.
* **Benefits:** Increased testability, maintainability, and flexibility of code.

# Constructor Injection
**Constructor Injection** involves passing dependencies through a class constructor. It ensures that the dependency is available when the object is instantiated.
```java
@Component
public class MyService {
    private final MyRepository myRepository;

    @Autowired
    public MyService(MyRepository myRepository) {
        this.myRepository = myRepository;
    }
}
```

# Component Scanning
`Component Scanning` automatically detects and registers beans within a Spring application context by scanning specified packages for classes annotated with `@Component`, `@Service`, `@Repository`, or `@Controller`.
* **Configuration:** Typically defined in the main application class or a configuration class using `@ComponentScan`.
```java
@SpringBootApplication
@ComponentScan(basePackages = "com.example.myapp")
public class MyAppApplication {
    public static void main(String[] args) {
        SpringApplication.run(MyAppApplication.class, args);
    }
}
```

# Setter Injection
**Setter Injection** involves injecting dependencies through setter methods. It allows for optional dependencies and later changes to the dependencies.
```java
@Component
public class MyService {
    private MyRepository myRepository;

    @Autowired
    public void setMyRepository(MyRepository myRepository) {
        this.myRepository = myRepository;
    }
}
```

# Field Injection
**Field Injection** uses reflection to inject dependencies directly into fields. It’s less recommended due to its limitations in testability and immutability.
```java
@Component
public class MyService {
    @Autowired
    private MyRepository myRepository;
}
```

# Qualifiers
**Qualifiers** are used to resolve ambiguity when multiple beans of the same type exist. The `@Qualifier` annotation specifies which bean to inject.
```java
@Component
public class MyService {
    private final MyRepository myRepository;

    @Autowired
    public MyService(@Qualifier("specificRepository") MyRepository myRepository) {
        this.myRepository = myRepository;
    }
}
```

# Primary
**Primary** designates a default bean to be preferred when multiple beans of the same type exist. The `@Primary` annotation is used to mark the default bean.
```java
@Component
@Primary
public class DefaultRepository implements MyRepository {
    // Implementation
}
```

# Lazy Initialization
**Lazy Initialization** delays the creation of a bean until it’s needed. This can save resources and improve startup time.
```java
@Component
@Lazy
public class MyService {
    // Implementation
}
```

# Bean Scopes
**Bean Scopes** define the lifecycle and visibility of a bean in the Spring context. Common scopes include:

* **Singleton (default):** A single instance per Spring context.
* **Prototype:** A new instance every time the bean is requested.
* **Request:** A single instance per HTTP request (web applications).
* **Session:** A single instance per HTTP session (web applications).
```java
@Component
@Scope("prototype")
public class MyService {
    // Implementation
}
```

# Bean Lifecycle
The **Bean Lifecycle** in Spring involves several stages from creation to destruction:

1. _**Instantiation:**_ Creating the bean instance.
2. _**Populate Properties:**_ Setting bean properties.
3. _**Bean Name Aware:**_ Calling setBeanName.
4. _**Bean Factory Aware:**_ Calling setBeanFactory.
5. _**Post Process Before Initialization:**_ Applying BeanPostProcessor before initialization.
6. _**Initializing Beans:**_ Calling afterPropertiesSet.
7. _**Custom Init Method:**_ Calling custom initialization methods.
8. _**Post Process After Initialization:**_ Applying BeanPostProcessor after initialization.
9. _**Bean Usage:**_ Using the bean.
10. _**Destruction:**_ Calling destroy and custom destroy methods.

# Java Config Bean
**Java Config Bean** uses Java configuration to define beans instead of XML. This is done using `@Configuration` and `@Bean` annotations.
```java
@Configuration
public class AppConfig {
    @Bean
    public MyService myService() {
        return new MyService(myRepository());
    }

    @Bean
    public MyRepository myRepository() {
        return new MyRepositoryImpl();
    }
}
```

# Summary
* **Dependency Injection:** Central concept promoting loose coupling and testability.
* **Constructor, Setter, and Field Injection:** Different ways to inject dependencies.
* **Component Scanning:** Automatically registers beans.
* **Qualifiers and Primary:** Resolve bean ambiguities.
* **Lazy Initialization:** Delay bean creation.
* **Bean Scopes:** Define bean lifecycle and visibility.
* **Bean Lifecycle:** Stages from creation to destruction.
* **Java Config Bean:** Use Java for bean configuration.

These concepts form the backbone of building scalable and maintainable applications in Spring Boot.