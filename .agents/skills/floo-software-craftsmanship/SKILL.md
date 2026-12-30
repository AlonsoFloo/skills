---
name: floo-software-craftsmanship
description: Software architecture, domain modeling, code logic & engineering patterns
license: Complete terms in LICENSE
metadata:
  author: github.com/AlonsoFloo
  keywords:
    - AlonsoFloo
    - floo
    - software-architecture
    - domain-modeling
    - solid
    - design-patterns
    - clean-code
    - refactoring
    - development-principles
---

# Software Craftsmanship

> Core architecture, domain modeling, pragmatic code logic & design principles

Treat the rules below as engineering guidance for AI coding assistants, code
reviewers, and software engineers. When a rule is context-dependent, prefer
explicit domain reasoning over mechanical application. Each rule links to its own
reference file in [references/](references/) with extended examples and deep
dives.

## Rule 1: Avoid Booleans for Complex State or Results

**Description:** Representing multi-faceted business logic or workflow states
using combinations of boolean flags creates invalid state space (e.g.
`isLoading = true` and `isSuccess = true`). Always model complex domain states
using explicit enum, sealed class, or union types.

**Spot it in review:** Two or more booleans (fields, properties or results) that together describe one state or outcome. A single independent flag (`isEnabled`, an `includeHeader` parameter) is fine.

**❌ DON'T**

```kotlin
data class PageState(
    var isLoading: Boolean = false,
    var isSuccess: Boolean = false,
    var isError: Boolean = false,
)
```

**✅ DO**

```kotlin
sealed class PageState {
    data object Idle : PageState
    data object Loading : PageState
    data class Success(val data: Any) : PageState
    data class Error(val message: String) : PageState
}
```

*See
[references/rule01.example.md](references/rule01.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 2: Prefer Strategy Pattern Over Unbounded Switches

**Description:** If you cannot predict or bound the number of branches in a
conditional before implementation, avoid giant `switch` or `when` trees.
Encapsulate variations using the Strategy Pattern or polymorphism to preserve
the Open/Closed Principle.

**Spot it in review:** A `when` / `switch` on a string, number or type tag whose cases form an open-ended list (formats, providers, payment types), often with an `else` fallback. An exhaustive `when` over a sealed type or a fixed enum is fine.

**❌ DON'T**

```kotlin
fun processPayment(type: String, amount: Double) {
    when (type) {
        "CREDIT" -> payWithCredit(amount)
        "PAYPAL" -> payWithPaypal(amount)
    }
}
```

**✅ DO**

```kotlin
interface PaymentStrategy {
    fun process(amount: Double)
}

class PaymentProcessor(private val strategies: Map<PaymentType, PaymentStrategy>) {
    fun processPayment(type: PaymentType, amount: Double) {
        strategies[type]?.process(amount) ?: throw IllegalArgumentException("Unsupported type")
    }
}
```

*See
[references/rule02.example.md](references/rule02.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 3: Enforce Immutability Post-Construction

**Description:** Once an object finishes construction, its state must remain
strictly immutable. Continuous post-construction mutation invites thread-safety
risks and subtle side effects. Encapsulate mutable state inside a dedicated
Builder or temporary construction block.

**Spot it in review:** A type exposes `var` properties or mutable collections, or shared state is mutated after construction. Local mutable variables inside a function are fine.

**❌ DON'T**

```kotlin
class NetworkRequest {
    var url: String = ""
    val headers: MutableMap<String, String> = mutableMapOf()
}
```

**✅ DO**

```kotlin
class NetworkRequest private constructor(
    val url: String,
    val headers: Map<String, String>,
) {
    class Builder {
        var url: String = ""
        private val headers = mutableMapOf<String, String>()
        fun header(key: String, value: String) = apply { headers[key] = value }
        fun build() = NetworkRequest(url, headers.toMap())
    }
}
```

*See
[references/rule03.example.md](references/rule03.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 4: Amdahl's Law

**Description:** The maximum overall speedup achieved by parallelizing a system
is strictly capped by the parts that must run sequentially (e.g., locks, file
I/O, UI rendering). Focus optimization efforts on sequential bottlenecks rather
than parallelizing already fast components.

**Spot it in review:** Added parallelism (threads, coroutines, worker pools) whose work all goes through one lock, connection, file or the main thread.

**❌ DON'T**

```kotlin
// Spawning 32 threads to process items while all threads wait on a single synchronous DB lock
```

**✅ DO**

```kotlin
// Eliminate the DB lock bottleneck first before scaling parallel workers
```

*See
[references/rule04.example.md](references/rule04.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 5: Law of Demeter (Principle of Least Knowledge)

**Description:** A method should only invoke methods of itself, its parameters,
objects it instantiates, or its direct component sub-objects. Avoid reaching
through nested object chains (e.g. `a.getB().getC().getD().doSomething()`).

**Spot it in review:** A call reaching through three or more objects' internals (`order.customer.account.address`) to get data or behavior. Fluent chains on one type (collection operators, builders) are fine.

**❌ DON'T**

```kotlin
val zipCode = user.getAccount().getAddress().getZipCode()
```

**✅ DO**

```kotlin
val zipCode = user.getZipCode()
```

*See
[references/rule05.example.md](references/rule05.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 6: SOLID Principles

**Description:** Enforce the 5 core software architecture principles: Single
Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and
Dependency Inversion.

**Spot it in review:** A new class or function with several reasons to change (I/O, business rules, formatting, transport), or a concrete dependency that blocks substitution in tests.

**❌ DON'T**

```kotlin
class UserManager {
    fun saveUser(user: User) { /* DB logic */ }
    fun sendEmail(user: User) { /* SMTP logic */ }
}
```

**✅ DO**

```kotlin
class UserRepository { fun save(user: User) { ... } }
class EmailNotifier { fun sendWelcome(user: User) { ... } }
```

*See
[references/rule06.example.md](references/rule06.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 7: Parse, Don't Validate

**Description:** Validation checks a predicate without refining the underlying
data type, forcing downstream functions to re-check validity. Parsing transforms
an unrefined type into a refined domain type at system boundaries, serving as a
static proof of validity.

**Spot it in review:** The same check repeated in several places, or input checked and then passed on as the raw type (a `String` email, an `Int` id) instead of a refined type built at the boundary.

**❌ DON'T**

```kotlin
fun validateNotEmpty(list: List<String>) {
    if (list.isEmpty()) throw IllegalArgumentException()
}
```

**✅ DO**

```kotlin
data class NonEmptyList<out T>(val head: T, val tail: List<T>) {
    companion object {
        fun <T> parse(list: List<T>): Result<NonEmptyList<T>> =
            if (list.isNotEmpty()) Result.success(NonEmptyList(list.first(), list.drop(1)))
            else Result.failure(IllegalArgumentException())
    }
}
```

*See
[references/rule07.example.md](references/rule07.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 8: Postel's Law (Robustness Principle)

**Description:** Be conservative in what you produce (output strictly validated,
spec-compliant data) and liberal in what you accept (parse inputs forgivingly,
ignoring unknown fields with sensible defaults).

**Spot it in review:** Decoding external data in a way that fails on unknown fields or missing optional ones, or producing output that is not strictly spec-compliant.

**❌ DON'T**

```kotlin
@Serializable
data class UserResponse(val id: String, val username: String) // Crashes on unexpected backend fields
```

**✅ DO**

```kotlin
val jsonConfig = Json { ignoreUnknownKeys = true }
@Serializable
data class UserResponse(val id: String, val username: String, val email: String = "")
```

*See
[references/rule08.example.md](references/rule08.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 9: Isolate Quirky Workarounds in Dedicated Spaces

**Description:** When a hack or vendor workaround is strictly unavoidable,
isolate it in a dedicated file and document the exact reason, bug ticket
reference, and condition for removal.

**Spot it in review:** A hack, magic delay or offset, or vendor workaround inline in regular code, without a bug reference and a removal condition.

**❌ DON'T**

```css
.btn-primary { margin-top: -3px; }
```

**✅ DO**

```css
/* Located in shame.css */
/* WORKAROUND (Safari 17 flexbox bug #12948): Offset button alignment */
.safari-legacy .btn-primary { margin-top: -3px; }
```

*See
[references/rule09.example.md](references/rule09.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 10: Knuth's Optimization Principle

**Description:** Premature optimization is the root of all evil. Write clean,
readable, correct code first. Do not add complex caching or manual memory hacks
until empirical benchmarks prove a bottleneck exists.

**Spot it in review:** A cache, bit trick, pool or manual memory tuning added without a measured bottleneck behind it.

**❌ DON'T**

```kotlin
// Writing custom bitwise cache before establishing performance requirements
```

**✅ DO**

```kotlin
// Implement straightforward logic, profile with trace tools, optimize bottlenecks
```

*See
[references/rule10.example.md](references/rule10.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 11: YAGNI (You Aren't Gonna Need It)

**Description:** Implement features only when you actually need them, never when
you merely foresee that you might need them. Unused abstraction layers add
complexity and surface area for bugs.

**Spot it in review:** An abstraction with a single implementation and no stated need, or an unused type parameter, option or extension point.

**❌ DON'T**

```kotlin
interface GenericDataStoreRepositoryFactoryProvider { ... } // Built "just in case"
```

**✅ DO**

```kotlin
class SimpleUserRepository(private val api: UserApi) { ... }
```

*See
[references/rule11.example.md](references/rule11.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 12: Prefer Scoped Declarations Over Top-Level State and Behavior

**Description:** Do not place variables or functions at the top level by default.

Top-level declarations are reserved for things that are explicitly intended to be general, shared, and independent of a specific feature, type, or domain object.

All feature-specific or contextual code must have an explicit owner or scope: an extension, private helper, feature/module scope, data type, object, class, namespace, or another cohesive abstraction.

The goal is not to ban top-level declarations. The goal is to make scope intentional: if a variable or function belongs to a concept, that concept should own it.

Tests never justify top-level scope: do not expose a function only so a test can call it. Test it through its owner, or inject it as a named collaborator.

**Spot it in review:** A new top-level variable or function that belongs to a feature or a type, or one exposed only for tests. Private constants and genuinely general helpers are fine.

**❌ DON'T**

```kotlin
val maxRetries = 3

fun formatUserName(user: User): String =
    "${user.firstName} ${user.lastName}"

fun calculateOrderTotal(order: Order): Money =
    /* ... */

internal fun applyDiscount(total: Money, code: DiscountCode): Money = // only called by tests
    /* ... */
```

**✅ DO**

```kotlin
private const val MAX_RETRIES = 3

fun User.formatName(): String =
    "$firstName $lastName"

fun interface DiscountPolicy {
    fun apply(total: Money, code: DiscountCode): Money
}

class OrderTotals(private val discountPolicy: DiscountPolicy) {
    fun calculate(order: Order): Money =
        /* ... */
}
```

Use the most natural scope for the language and domain:

- `private` for implementation details
- extensions for behavior that naturally belongs to an existing type
- feature/module scopes for feature-specific behavior
- data/value types when state and behavior form a cohesive concept
- objects/namespaces when a concept requires a named singleton or namespace
- top-level declarations only when the declaration is intentionally general

A top-level declaration should therefore be treated as an explicit architectural decision, not the default place to put code.

*See [references/rule12.example.md](references/rule12.example.md) for examples in Swift, Kotlin, JavaScript, Java, and Python.*

______________________________________________________________________

## Rule 13: Prefer Structured Concurrency Over Callbacks

**Description:** In data layers, asynchronous results travel through the return
type. With structured concurrency the caller owns the lifecycle, errors
propagate naturally, and the signature states exactly what it produces.

The rules:

- Single result → `suspend fun` (Kotlin) / `async throws` (Swift) returning the
  value.
- Stream of events (progress, updates, observation) → `Flow<T>` (Kotlin) /
  `AsyncStream<T>` (Swift) as the return type.
- Synchronous closures (`map`, `filter`, configuration, DSLs, builders) → OK.
- Closures stored as dependencies (a factory or provider injected through a
  constructor or DI) → NOT OK: declare a named factory type (`fun interface` in
  Kotlin, `protocol` in Swift). A function type is an anonymous contract: no
  name, no documentation, ambiguous in a DI graph, and hard to fake or verify
  in unit tests.
- UI (Compose, SwiftUI) → OK and idiomatic: `onClick`, `onValueChange` lift a UI
  event from child to parent, with no data logic.
- Callback-based third-party libraries (e.g. Ktor `onDownload`) → consume them
  internally, but wrap them in the data source to expose a `Flow`. The rule
  applies to your API, not to your dependencies.

**Spot it in review:** A data-layer API returning its result through `on…` callbacks, or a function type stored as a constructor dependency. UI event lambdas and synchronous closures are fine.

**❌ DON'T**

```kotlin
fun getUser(id: String, onResult: (User) -> Unit, onError: (Throwable) -> Unit)

fun download(url: String, onProgress: (Float) -> Unit, onDone: (File) -> Unit)

class SyncWorker(private val createClient: () -> HttpClient)
```

**✅ DO**

```kotlin
suspend fun getUser(id: String): User

fun download(url: String): Flow<DownloadState>

fun interface HttpClientFactory {
    fun create(): HttpClient
}

class SyncWorker(private val clientFactory: HttpClientFactory)
```

In one sentence: if a closure exists to receive an asynchronous result, it must
become a return type; if a closure is stored as a dependency, it must become a
named type.

*See
[references/rule13.example.md](references/rule13.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 14: One Decision Lives in One Place

**Description:** A business rule, a threshold or a constant is written once.
Share it as soon as a second copy would appear. The test: if this decision
changes, how many places must be edited? More than one means it is duplicated.

Code that only looks alike is not duplication. Two pieces that can change
independently stay separate, even when their text is identical today.

Apply it to new and changed code. Mention an older duplicate at most once, and
do not fix it without being asked.

**Spot it in review:** The same limit, rate, format or condition written in two places that must stay in sync. Similar-looking code with separate reasons to change is fine.

**❌ DON'T**

```kotlin
class SignUpForm {
    fun accepts(password: String): Boolean = password.length >= 12
}

class ResetPasswordForm {
    fun accepts(password: String): Boolean = password.length >= 12
}
```

**✅ DO**

```kotlin
object PasswordPolicy {
    private const val MIN_LENGTH = 12

    fun accepts(password: String): Boolean = password.length >= MIN_LENGTH
}
```

*See
[references/rule14.example.md](references/rule14.example.md)
for detailed reference cases.*

______________________________________________________________________

## Rule 15: One Level of Abstraction per Function

**Description:** A function either tells the steps or does the detail of one
step, not both. The reader should understand the function without decoding
low-level work in the middle of the story.

There is no line or complexity limit. Do not split a function that already reads
at one level only to make it shorter.

Apply it to new and changed code. Mention an older function at most once, and do
not split it without being asked.

**Spot it in review:** A function that mixes named steps with parsing, index arithmetic or formatting, or that needs comments to separate its phases. A long function that stays at one level is fine.

**❌ DON'T**

```kotlin
fun importTrip(file: File): Trip {
    val points = file.readLines().drop(1).map { line ->
        val cells = line.split(";")
        Point(cells[0].toDouble(), cells[1].toDouble())
    }
    val trip = buildTrip(points)
    repository.save(trip)
    return trip
}
```

**✅ DO**

```kotlin
fun importTrip(file: File): Trip {
    val points = parsePoints(file)
    val trip = buildTrip(points)
    repository.save(trip)
    return trip
}

private fun parsePoints(file: File): List<Point> =
    file.readLines().drop(1).map(::parsePoint)

private fun parsePoint(line: String): Point {
    val (latitude, longitude) = line.split(";")
    return Point(latitude.toDouble(), longitude.toDouble())
}
```

*See
[references/rule15.example.md](references/rule15.example.md)
for detailed reference cases.*
