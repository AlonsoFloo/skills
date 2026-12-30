---
name: floo-testing-craftsmanship
description: Testing conventions, behavioral naming, structured test layout & reactive stream testing
license: Complete terms in LICENSE
metadata:
  author: github.com/AlonsoFloo
  keywords:
    - AlonsoFloo
    - floo
    - testing
    - unit-testing
    - test-naming
    - turbine
    - reactive-streams
    - kotlin-flow
---

# Testing Craftsmanship

> Testing conventions, structured behavioral layout & reactive stream testing

Treat the rules below as engineering guidance for AI coding assistants, code
reviewers, and software engineers. Each rule links to its own
reference file in [references/](references/) with extended examples and deep
dives.

## Rule 1: Standardize Unit Test Naming Conventions

**Description:** Unit tests serve as living documentation. Test names must be
highly descriptive and follow a strict behavioral format:
`given <context> - on <action> - it should <expected behavior>`.

**❌ DON'T**

```kotlin
@Test
fun testUserLogin() { ... }
```

**✅ DO**

```kotlin
@Test
fun `given valid credentials - on login - it should emit success state`() { ... }
```

*See
[references/rule01.example.md](references/rule01.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 2: Structure Unit Tests with SETUP, RUN, ASSERT

**Description:** Every unit test must be visually divided into three distinct
phases using explicit block comments: `// SETUP`, `// RUN`, and `// ASSERT`.

**❌ DON'T**

```kotlin
@Test
fun `given active user - on get profile - it should return profile data`() {
    val mockRepo = mock<UserRepository>()
    val viewModel = UserViewModel(mockRepo)
    whenever(mockRepo.getUser()).thenReturn(mockUser)
    viewModel.loadProfile()
    assertEquals(mockUser, viewModel.uiState.value.user)
}
```

**✅ DO**

```kotlin
@Test
fun `given active user - on get profile - it should return profile data`() {
    // SETUP
    val mockUser = User(id = "123", name = "Alice")
    val mockRepo = mock<UserRepository>()
    whenever(mockRepo.getUser()).thenReturn(mockUser)
    val viewModel = UserViewModel(mockRepo)

    // RUN
    viewModel.loadProfile()

    // ASSERT
    val currentState = viewModel.uiState.value
    assertEquals(mockUser, currentState.user)
    verify(mockRepo, times(1)).getUser()
}
```

*See
[references/rule02.example.md](references/rule02.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 3: Use Turbine for Testing Kotlin Flows

**Description:** Testing asynchronous reactive streams (like `Flow` or
`StateFlow` in Kotlin) using raw coroutine builders, manual lists, or `delay()`
is flaky and leads to race conditions. Always use the **Turbine** library to
test Flows sequentially and deterministically.

**❌ DON'T**

```kotlin
@Test
fun `given data - on load - it should emit loading then success`() = runTest {
    val emittedStates = mutableListOf<UiState>()
    val job = launch { viewModel.uiState.toList(emittedStates) }
    viewModel.loadData()
    advanceUntilIdle()
    assertEquals(UiState.Loading, emittedStates[0])
    job.cancel()
}
```

**✅ DO**

```kotlin
@Test
fun `given data - on load - it should emit loading then success`() = runTest {
    // SETUP
    val viewModel = MyViewModel(repository)

    // RUN & ASSERT
    viewModel.uiState.test {
        assertEquals(UiState.Idle, awaitItem())
        viewModel.loadData()
        assertEquals(UiState.Loading, awaitItem())
        assertEquals(UiState.Success, awaitItem())
        cancelAndIgnoreRemainingEvents()
    }
}
```

*See
[references/rule03.example.md](references/rule03.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 4: A Test Must Fail When the Behavior Breaks

**Description:** A test that still passes when the code is wrong protects
nothing. For bug fixes and business logic, prove it: break the code on purpose,
run the test, watch it fail for the expected reason, then restore the code.

This is not test-first development. The test can be written after the code.

**Spot it in review:** A test with no assertion, one that only checks that a mock was called, or one that would still pass if the function returned a fixed value.

**❌ DON'T**

```kotlin
@Test
fun `given a price of 100 - on check - it should be expensive`() {
    // RUN
    val result = isExpensive(price = 250) // still passes if >= becomes >

    // ASSERT
    assertTrue(result)
}
```

**✅ DO**

```kotlin
@Test
fun `given a price of 100 - on check - it should be expensive`() {
    // RUN
    val result = isExpensive(price = 100) // fails if >= becomes >

    // ASSERT
    assertTrue(result)
}
```

*See
[references/rule04.example.md](references/rule04.example.md)
for detailed reference cases.*
