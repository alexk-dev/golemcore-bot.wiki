# Coding Guide

Code style, conventions, and best practices for the GolemCore Bot codebase.

---

## Commit Messages

Follows [Conventional Commits 1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).

### Format

```
<type>[optional scope]: <description>

[optional body]

[optional footer(s)]
```

### Types

| Type | When to use |
|------|-------------|
| `feat` | New feature or capability |
| `fix` | Bug fix |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test` | Adding or updating tests |
| `docs` | Documentation only |
| `chore` | Build config, CI, dependencies, tooling |
| `perf` | Performance improvement |
| `style` | Formatting, whitespace (no logic change) |

### Scope

Use module or area name: `llm`, `telegram`, `tools`, `skills`, `mcp`, `auto`, `routing`, `security`, `storage`, `loop`.

### Examples

```
feat(tools): add BrowserTool screenshot mode
fix(llm): handle empty response from Anthropic API
refactor(routing): extract MessageContextAggregator
test(mcp): add McpClient lifecycle tests
chore: upgrade langchain4j to 1.0.0-beta2
feat(skills)!: rename nextSkill to next_skill in YAML
```

### Rules

- Imperative mood: "add feature", not "added feature"
- First line under 72 characters
- No period at end of subject
- Breaking changes: append `!` + `BREAKING CHANGE:` footer

---

## Java Style

### Explicit Type Declarations

Always declare types explicitly. **Do not use `var`.**

```java
// Correct
List<Skill> available = getAvailableSkills();
String sessionId = buildSessionId(channelType, chatId);

// Incorrect
var available = getAvailableSkills();
```

### Constructor Injection

All beans use constructor injection via `@RequiredArgsConstructor`. Field injection (`@Autowired`) is **prohibited**.

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class SessionService implements SessionPort {
    private final StoragePort storagePort;
    private final ObjectMapper objectMapper;
    private final Clock clock;
}
```

For circular dependencies, use `@Lazy`:
```java
@Lazy
private final AutoModeScheduler autoModeScheduler;
```

### Class Organization

```java
@Service
@RequiredArgsConstructor
@Slf4j
public class ExampleService {
    // 1. Static constants
    private static final String DIR_NAME = "examples";

    // 2. Injected dependencies (private final)
    private final StoragePort storagePort;

    // 3. Mutable state
    private final Map<String, Item> cache = new ConcurrentHashMap<>();

    // 4. @PostConstruct
    // 5. Public interface methods (@Override)
    // 6. Public methods
    // 7. Private methods
}
```

### Naming Conventions

**Classes:**

| Suffix | Layer | Example |
|--------|-------|---------|
| `*Service` | Domain services | `SessionService` |
| `*System` | Pipeline systems | `LlmExecutionSystem` |
| `*Tool` | Tool implementations | `FileSystemTool` |
| `*Adapter` | Outbound adapters | `Langchain4jAdapter` |
| `*Port` | Port interfaces | `LlmPort`, `StoragePort` |
| `*Component` | Component interfaces | `ToolComponent` |

**Methods:**

| Pattern | Purpose | Example |
|---------|---------|---------|
| `get*` | Retrieve (throw if missing) | `getSession()` |
| `find*` | Lookup (return Optional) | `findByName()` |
| `is*`, `has*` | Boolean query | `isEnabled()` |
| `create*`, `build*` | Factory | `createSession()` |
| `process` | Pipeline processing | `system.process(ctx)` |
| `execute` | Run action | `tool.execute(params)` |

---

## Lombok

| Annotation | Where | Purpose |
|------------|-------|---------|
| `@RequiredArgsConstructor` | Services, adapters, systems | Constructor injection |
| `@Slf4j` | Any class that logs | `log` field |
| `@Data` | Domain model POJOs | Getters, setters, etc. |
| `@Builder` | Models, request/response | Builder pattern |
| `@NoArgsConstructor` | Jackson-deserialized models | JSON parsing |

### Gotcha: Computed getters

`@Data` + computed getter = serialized by Jackson. Use `@JsonIgnore`:

```java
@Data
public class Goal {
    private List<AutoTask> tasks;

    @JsonIgnore
    public long getCompletedTaskCount() { ... }
}
```

---

## Spring Patterns

### All Beans Always Exist

Use `isEnabled()` -- never `@ConditionalOnProperty`:

```java
@Override
public boolean isEnabled() {
    return properties.getTools().getBraveSearch().isEnabled()
            && properties.getTools().getBraveSearch().getApiKey() != null;
}
```

### Static @Bean Methods

`@Bean` methods in `@Configuration` classes with injected fields must be `static`:

```java
@Configuration
@RequiredArgsConstructor
public class AutoConfiguration {
    private final List<ChannelPort> channels;

    @Bean
    public static Clock clock() {  // static!
        return Clock.systemUTC();
    }
}
```

---

## Logging

Use `@Slf4j`. Parametrized messages only:

```java
// Correct
log.info("Session created: {}", sessionId);
log.error("Failed to save: {}", id, exception);

// Incorrect
log.info("Session created: " + sessionId);
```

| Level | Use for |
|-------|---------|
| `error` | Failures needing attention (with exception) |
| `warn` | Recoverable issues |
| `info` | Milestones |
| `debug` | Internal flow |

Use `[Area]` prefix: `log.info("[AutoMode] Created goal '{}'", title);`

---

## Error Handling

- No custom exception hierarchy. Use standard exceptions.
- `Optional` for lookups that may not find results.
- Never return `null` from public methods.
- Mark intentional broad catches with `// NOSONAR`.

---

## Testing

### Naming

```java
@Test
void shouldCreateNewSessionWhenNoneExists() { }

@Test
void shouldRejectPathTraversalAttempt() { }
```

### Pattern: Arrange-Act-Assert

```java
@Test
void shouldCompactWhenThresholdExceeded() {
    // Arrange
    AgentSession session = createSessionWithMessages(50);
    when(llmPort.chat(any())).thenReturn(response);

    // Act
    sessionService.compactWithSummary(session, 10);

    // Assert
    assertEquals(11, session.getMessages().size());
}
```

### Mocking

Use Mockito. Create mocks in `@BeforeEach`:

```java
@BeforeEach
void setUp() {
    storagePort = mock(StoragePort.class);
    service = new SessionService(storagePort, mapper, clock);
}
```

For varargs, use custom `Answer`:
```java
LlmPort llm = mock(LlmPort.class, invocation -> {
    if (invocation.getMethod().getName().equals("chat")) {
        return LlmResponse.builder().content("response").build();
    }
    return null;
});
```

---

## Architecture Rules

### Port/Adapter Boundaries

```
domain/ --> port/         (allowed)
domain/ --> adapter/      (PROHIBITED)
adapter/ --> port/        (allowed)
adapter/ --> domain/      (allowed for models and services)
```

### Agent Systems

Implement `AgentSystem` with `@Order`. Check `shouldProcess()`:

```java
@Component
@Order(25)
public class DynamicTierSystem implements AgentSystem {
    @Override
    public boolean shouldProcess(AgentContext context) {
        return context.getIteration() > 0;
    }
}
```

### Tools

Use `ToolResult.success(output)` and `ToolResult.failure(error)`. Never use `CompletableFuture.supplyAsync()` with `AgentContextHolder`.

### Models

Use `@Builder` for construction. `AgentContext` has no no-arg constructor:

```java
AgentContext context = AgentContext.builder()
    .session(session)
    .messages(messages)
    .chatId("123")
    .build();
```
