# Contributing

Guidelines and instructions for contributing to GolemCore Bot.

---

## Getting Started

### Prerequisites

- Java 17+
- Maven 3.x
- Git
- At least one LLM API key

### Fork and Clone

```bash
git clone https://github.com/YOUR_USERNAME/golemcore-bot.git
cd golemcore-bot
git remote add upstream https://github.com/ORIGINAL_OWNER/golemcore-bot.git
```

### Install Pre-commit Hooks

```bash
pip install pre-commit
pre-commit install
```

Hooks: PMD, trailing whitespace, YAML/JSON validation, merge conflict detection, large file check, private key detection.

---

## Development Workflow

### 1. Create a Branch

```bash
git checkout -b feature/your-feature-name
# or: fix/bug-description, refactor/..., docs/..., test/...
```

### 2. Make Changes

- Follow existing code style (see [[Coding Guide]])
- Add tests for new features
- Keep commits focused and atomic

### 3. Run Quality Checks

```bash
# All checks (strict mode)
mvn clean verify -P strict

# Individual checks
mvn test              # Unit tests
mvn pmd:check         # PMD
mvn spotbugs:check    # SpotBugs
```

### 4. Commit

Follow [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/):

```
feat(skills): add pipeline auto-transition

Implements automatic skill transitions based on nextSkill field.
Adds SkillPipelineSystem (order=55).

Fixes #123
```

### 5. Push and Create PR

```bash
git push origin feature/your-feature-name
```

---

## Code Quality Standards

### Requirements

- All tests pass (`mvn test`)
- PMD: no violations
- SpotBugs: no bugs (Medium+ priority)
- No compiler warnings

### Key Rules

- **Conventional Commits** for messages
- **No `var`** -- explicit types always
- **Constructor injection** via `@RequiredArgsConstructor`
- **No wildcard imports**
- **Parametrized logging** only

See [[Coding Guide]] for the full reference.

### Design Principles

1. Component-based design (`Component` interface)
2. Interface-based ports
3. Ordered pipeline systems (`@Order`)
4. All beans exist; `isEnabled()` for runtime checks
5. Fail-safe defaults

---

## Testing

### Writing Tests

- Unit tests: test classes in isolation
- Mock external dependencies with Mockito
- Test naming: `shouldDoSomethingWhenCondition()`

### Running Tests

```bash
mvn test                                    # All tests
mvn test -Dtest=SessionServiceTest          # Specific class
mvn test -Dtest=SessionServiceTest#method   # Specific method
mvn test jacoco:report                      # With coverage
```

### Coverage

- Minimum: 70% line coverage
- Target: 80%+ for new code
- Critical paths: 90%+

---

## Pull Request Checklist

- [ ] All tests pass (`mvn test`)
- [ ] Quality checks pass (`mvn clean verify -P strict`)
- [ ] No compiler warnings
- [ ] New features have tests
- [ ] Documentation updated
- [ ] Commit messages are descriptive
- [ ] Branch up-to-date with upstream main

### PR Description Template

```markdown
## Description
Brief description of changes.

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
Describe how you tested your changes.

Fixes #(issue number)
```

---

## Review Process

1. **Automated checks** -- CI runs tests and quality checks
2. **Code review** -- Maintainer reviews code
3. **Revisions** -- Address feedback
4. **Approval** -- Maintainer approves
5. **Merge** -- Merged to main

---

## Adding New Components

### New Tool

See [[Tools]] for the full guide.

### New LLM Provider

1. Implement `LlmProviderAdapter`
2. Register in `LlmAdapterFactory`
3. Add config under `bot.llm.<provider>.*`

### New Channel

1. Implement `ChannelPort`
2. Wire to `AgentLoop.processMessage()`
3. Add config under `bot.channels.<name>.*`

### New Pipeline System

1. Implement `AgentSystem`
2. Set `@Order(N)` for pipeline position
3. Implement `process(AgentContext)`, `shouldProcess()`, `isEnabled()`

---

## License

By contributing, you agree to license your contributions under **Apache License 2.0**.

You grant:
- **Copyright license** (Section 2) for your code
- **Patent license** (Section 3) for your contributions

You retain copyright. If you sue the project for patent infringement, your patent license terminates (defensive termination).
