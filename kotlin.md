# Kotlin

[← Оглавление](README.md) · Многопоточность в Java — [concurrency.md](concurrency.md) · Spring — [spring.md](spring.md)

## Чем Kotlin отличается от Java (вопрос «на разогрев»)

**Коротко:** null-безопасность в системе типов, лаконичность (data-классы, свойства, вывод типов, именованные и дефолтные параметры), функции-расширения, корутины на уровне языка, неизменяемость по умолчанию в коллекциях, нет проверяемых исключений. Полностью совместим с Java в обе стороны и компилируется в тот же байткод.

- Классы и методы по умолчанию **`final`** (в Java — наоборот). Открыть — `open`.
- `val` — неизменяемая ссылка (как `final`), `var` — изменяемая.
- Нет примитивов на уровне языка: `Int`, `Long` компилируются в `int`/`long`, где возможно, и в `Integer`, где нужен объект (nullable-тип, generics).
- Нет `static` — вместо него `companion object`, функции верхнего уровня и `object`.
- `==` в Kotlin — это `equals()`, `===` — сравнение ссылок.
- `when` вместо `switch` — выражение, работает с типами, диапазонами и любыми условиями.
- Строковые шаблоны: `"Hello, $name, сумма ${order.total}"`.
- Компилятор **K2** (Kotlin 2.0, 2024) — новый фронтенд компилятора, заметно быстрее компиляция.

## Null-безопасность

```kotlin
var name: String = "a"     // не может быть null — компилятор не даст присвоить null
var email: String? = null  // nullable-тип

email.length               // ошибка компиляции
email?.length              // safe call: null, если email == null
email?.length ?: 0         // Elvis: значение по умолчанию
email!!.length             // «я уверен»: NPE, если null — использовать как можно реже
if (email != null) email.length   // smart cast: внутри if компилятор знает, что не null

email?.let { send(it) }    // выполнить блок, только если не null
```

- **Platform types (`String!`)** — значения из Java-кода: Kotlin не знает, может ли там быть null, и не проверяет. Здесь NPE возможен. Помогают аннотации `@Nullable`/`@NonNull` в Java-коде (Spring Framework 7 / Boot 4 перешли на аннотации **JSpecify**, и Kotlin видит null-безопасность Spring API).
- `lateinit var` — «проинициализирую позже, не null» (для DI в поле, тестов). Обращение до инициализации — `UninitializedPropertyAccessException`. Только для `var` и не-примитивов.
- `by lazy { }` — ленивое вычисление при первом обращении, по умолчанию потокобезопасно (synchronized).

## Классы

```kotlin
data class Money(val amount: BigDecimal, val currency: String)   // equals/hashCode/toString/copy/componentN

val m2 = m1.copy(amount = BigDecimal.TEN)    // копия с изменённым полем
val (amount, currency) = m1                  // деструктуризация

sealed interface PaymentResult {
    data class Success(val id: String) : PaymentResult
    data class Failure(val reason: String) : PaymentResult
    data object Pending : PaymentResult
}

fun render(r: PaymentResult) = when (r) {     // без else: компилятор проверяет, что все варианты учтены
    is PaymentResult.Success -> "ok ${r.id}"  // smart cast
    is PaymentResult.Failure -> "fail ${r.reason}"
    PaymentResult.Pending    -> "wait"
}

object Config { val timeout = 30 }            // синглтон

class User private constructor(val name: String) {
    companion object {                         // «статические» члены
        fun of(name: String) = User(name.trim())
    }
}

@JvmInline value class UserId(val value: Long)   // обёртка-тип без накладных расходов (в рантайме — просто long)
```

- **`data class`**: `equals`, `hashCode`, `toString`, `copy`, `componentN` — только по свойствам **основного конструктора**. Не может быть `open`/`abstract`.
- **`sealed`** — закрытая иерархия, все наследники известны компилятору → исчерпывающий `when`. Идеально для результатов операций, состояний, событий.
- **`object`** — синглтон, создаётся лениво и потокобезопасно. `companion object` — объект внутри класса.
- **`value class`** — типобезопасная обёртка (`UserId` вместо голого `Long`), компилятор по возможности разворачивает её до примитива.
- Свойства: `val name: String` — поле + геттер (+ сеттер для `var`). Можно свой `get()`/`set()`.
- Делегирование: `class Repo(private val delegate: List<X>) : List<X> by delegate` — реализация интерфейса через делегат (композиция без шаблонного кода).

## Функции

- Параметры по умолчанию и именованные аргументы — вместо перегрузок и билдеров: `createUser(name = "Иван", active = false)`. Для вызова из Java — `@JvmOverloads`.
- **Функции-расширения:** `fun String.isEmail(): Boolean = contains("@")` → `"a@b".isEmail()`. Разрешаются **статически** (по объявленному типу, а не реальному), не имеют доступа к `private` членам. Это синтаксический сахар над статической функцией.
- Функции высшего порядка и лямбды: `fun retry(times: Int, block: () -> Unit)`; если лямбда — последний аргумент, её выносят за скобки: `retry(3) { call() }`.
- **`inline`-функции** — тело функции и лямбды встраиваются в место вызова: нет объекта лямбды, можно `return` из внешней функции внутри лямбды. **`reified`** параметр типа (только в `inline`) — тип доступен во время выполнения: `inline fun <reified T> parse(json: String): T = mapper.readValue(json, T::class.java)`.
- Infix и operator-функции: `1 to "one"`, перегрузка `+`, `[]`.

### Scope-функции — частый вопрос

| Функция | Объект внутри как | Возвращает | Типичное применение |
|---|---|---|---|
| `let` | `it` | результат лямбды | действие над nullable: `x?.let { }`, преобразование |
| `run` | `this` | результат лямбды | вычислить что-то с объектом |
| `with(obj)` | `this` | результат лямбды | несколько вызовов на одном объекте |
| `apply` | `this` | **сам объект** | настройка объекта: `User().apply { name = "a"; age = 3 }` |
| `also` | `it` | **сам объект** | побочное действие: `.also { log.info("создан $it") }` |

## Коллекции

- Интерфейсы разделены: `List`/`Set`/`Map` — **только чтение**, `MutableList`/... — изменяемые. Это ограничение интерфейса, а не неизменяемость объекта: под `List` может лежать `ArrayList`.
- `listOf`, `mutableListOf`, `mapOf("a" to 1)`, `buildList { add(1) }`.
- Богатое API прямо на коллекциях: `filter`, `map`, `groupBy`, `associateBy`, `partition`, `chunked`, `windowed`, `sumOf`, `firstOrNull`. Эти операции **жадные**: каждая создаёт новый список.
- **`Sequence`** (`asSequence()`) — ленивые операции, как Java Stream: для длинных цепочек и больших коллекций без промежуточных списков.

## Корутины

**Коротко:** корутина — приостанавливаемое вычисление. `suspend`-функция может приостановиться (ожидая сеть или БД), **не блокируя поток**; поток в это время выполняет другие корутины. Код при этом пишется последовательно, без колбэков. Корутины очень лёгкие — можно запустить сотни тысяч.

```kotlin
suspend fun loadProfile(id: Long): Profile = coroutineScope {
    val user   = async { userClient.get(id) }        // запускаются параллельно
    val orders = async { orderClient.list(id) }
    Profile(user.await(), orders.await())            // если одна упадёт — вторая отменится
}
```

### Основные понятия

- **`suspend`** — функция, которая может приостановиться. Вызывается только из другой `suspend`-функции или из корутины. Компилятор превращает её в конечный автомат с объектом `Continuation` (CPS-преобразование): точки приостановки — состояния автомата.
- **Билдеры:** `launch` — запустить и не ждать результата (возвращает `Job`); `async` — запустить и получить результат позже (`Deferred<T>`, `await()`); `runBlocking` — блокирует текущий поток до завершения (только для `main` и тестов, **не в продакшн-коде** внутри сервиса).
- **`CoroutineScope`** — область жизни корутин. **Структурная конкурентность (structured concurrency):** корутина-родитель ждёт всех детей; ошибка ребёнка отменяет родителя и остальных детей; отмена родителя отменяет детей. Корутины не «утекают».
- `coroutineScope { }` — дочерняя область: ждёт всех, ошибка одного отменяет всех. `supervisorScope { }` — ошибка одного ребёнка **не** отменяет остальных.
- **`GlobalScope`** — без родителя и без отмены; почти всегда ошибка (утечки).
- **`Job`** — ручка корутины: `cancel()`, `join()`. **`SupervisorJob`** — ошибки детей не распространяются вверх.

### Диспетчеры — на каких потоках выполняется

| Диспетчер | Потоки | Для чего |
|---|---|---|
| `Dispatchers.Default` | по числу ядер | вычисления, нагрузка на CPU |
| `Dispatchers.IO` | большой пул (до 64 или числа ядер, если больше), общий с Default | **блокирующие** вызовы: JDBC, файлы, старые клиенты |
| `Dispatchers.Main` | UI-поток | Android/десктоп |
| `Dispatchers.Unconfined` | где придётся | редко, тесты |

```kotlin
val rows = withContext(Dispatchers.IO) { jdbcTemplate.query(...) }   // блокирующий код — на IO
```

**Главная ошибка:** вызвать блокирующий код (JDBC, `Thread.sleep`, синхронный HTTP-клиент) в корутине на `Default` или на event loop WebFlux. Поток заблокирован, корутины на нём стоят. Блокирующее — в `withContext(Dispatchers.IO)`; для ожидания — `delay()`, а не `Thread.sleep()`.

### Отмена и исключения

- Отмена **кооперативная**: корутина отменяется в точках приостановки (`delay`, `await`, `withContext`, `yield`) — там бросается `CancellationException`. Долгий цикл вычислений без приостановок нужно проверять вручную: `ensureActive()` / `isActive`.
- **Нельзя глотать `CancellationException`** (`catch (e: Exception)` её ловит!) — ломает отмену. Пробрасывать дальше или ловить конкретные исключения.
- В `launch` необработанное исключение уходит родителю (и в `CoroutineExceptionHandler` у корня); в `async` — выбросится при `await()`.
- `withTimeout(1000) { }` — отменить блок по таймауту.

### Flow

- **`Flow<T>`** — холодный асинхронный поток значений (аналог `Flux` в Reactor и `Sequence` для suspend): ничего не происходит, пока не вызвали терминальный оператор `collect`.
- Операторы: `map`, `filter`, `flatMapMerge`, `buffer`, `catch`, `retry`, `flowOn(Dispatchers.IO)` (меняет диспетчер для операций **выше** по цепочке).
- `StateFlow` (хранит последнее значение) и `SharedFlow` — **горячие** потоки, рассылка нескольким подписчикам.
- Backpressure естественный: `emit` приостанавливается, пока `collect` не обработал значение.

### Корутины в Spring

- Spring WebFlux (и Spring MVC с версии 5.3) поддерживают `suspend`-методы контроллеров и `Flow` в ответе. Spring Data — `CoroutineCrudRepository` для R2DBC.
- `kotlinx-coroutines-reactor`: `mono { }`, `.awaitSingle()` — мост между Reactor и корутинами.
- `@Transactional` работает с `suspend`-функциями только с реактивным менеджером транзакций (R2DBC). С JDBC — блокирующий код и `Dispatchers.IO`.
- Корутины vs виртуальные потоки vs WebFlux — в [concurrency.md](concurrency.md#10-виртуальные-потоки-java-21).

## Kotlin и Spring / JPA — подводные камни

- **Классы `final` по умолчанию**, а Spring создаёт CGLIB-прокси наследованием (`@Transactional`, `@Configuration`, `@Cacheable`). Нужен плагин компилятора **`kotlin-spring`** (all-open) — он делает `open` классы с аннотациями Spring. Без него `@Transactional` на final-методах молча не работает.
- **JPA-сущности:** нужен плагин **`kotlin-jpa`** (no-arg) — генерирует конструктор без аргументов для Hibernate; классы и свойства сущностей должны быть `open` (all-open для `@Entity`), иначе не работают ленивые прокси.
- **Не делать сущности `data class`:** сгенерированные `equals`/`hashCode`/`toString` по всем полям тянут ленивые связи (лишние запросы, `LazyInitializationException`, бесконечная рекурсия в двунаправленных связях) и ломают контракт при смене id. Обычный класс + `equals`/`hashCode` по id или бизнес-ключу.
- Jackson — модуль `jackson-module-kotlin` (Spring Boot подключает сам), чтобы работали data-классы без пустого конструктора и параметры по умолчанию.
- Конфигурация — `@ConfigurationProperties` с data-классом и `val` (binding через конструктор).
- Внедрение зависимостей — через конструктор: `class OrderService(private val repo: OrderRepository)`.

## Совместимость с Java

- `@JvmStatic` — сделать метод `companion object` настоящим статическим для Java.
- `@JvmField` — открыть свойство как поле без геттера.
- `@JvmOverloads` — сгенерировать перегрузки для параметров по умолчанию.
- `@Throws(IOException::class)` — объявить проверяемое исключение для Java-кода.
- Kotlin-код из Java выглядит как обычные классы: свойства — геттеры/сеттеры, функции верхнего уровня — статические методы класса `ИмяФайлаKt`.

## Короткие ответы

- **`val` vs `var` vs `const val`?** Неизменяемая ссылка / изменяемая / константа времени компиляции (только примитивы и `String`, верхний уровень или `object`).
- **`lateinit` vs `by lazy`?** `lateinit var` — присвоим позже снаружи; `by lazy` — `val`, значение вычислится само при первом обращении.
- **Что такое `Unit`, `Nothing`, `Any`?** `Unit` — «нет значения» (как `void`, но это объект). `Nothing` — функция никогда не возвращает (всегда бросает исключение, `TODO()`), подтип всех типов. `Any` — корень иерархии (как `Object`), `Any?` — включая null.
- **Есть ли checked exceptions?** Нет. Для Java-вызывающих — `@Throws`.
- **Как работает extension-функция под капотом?** Статический метод, где получатель — первый параметр. Не переопределяется полиморфно.
- **Чем `launch` отличается от `async`?** `Job` без результата против `Deferred` с результатом; ошибка `launch` сразу идёт родителю, ошибка `async` — при `await`.
- **Корутина vs поток?** Корутина — объект в куче с состоянием автомата, приостанавливается без блокировки потока; потоков мало и они дорогие, корутин — сотни тысяч.

## Блиц: inline и reified

Вопросы-сценарии с собеседований. Отвечать по схеме **что это → как работает → подвох**.

<details><summary>1. В fun &lt;T&gt; parse(json: String): T не компилируется T::class. Почему и как исправить? Что делает inline и когда его не ставить?</summary>

**Почему:** стирание типов. Дженерики JVM существуют только при компиляции, в байткоде `T` превращается в `Object`, и во время выполнения узнать `T` нельзя.

**Как исправить:** сделать функцию `inline`, а параметр — `reified`:

```kotlin
inline fun <reified T> parse(json: String): T = mapper.readValue(json, T::class.java)

val user = parse<User>(json)
```

`reified` работает **только в `inline`-функциях**: компилятор копирует тело в место вызова и подставляет туда настоящий тип (`User::class.java`). Без `inline` — передать тип явно: `fun <T> parse(json: String, type: Class<T>)` или `TypeReference` для `List<User>`. Подвох: `reified`-функцию нельзя вызвать из Java.

**Что делает `inline`:** тело функции и переданные лямбды встраиваются в место вызова. Отсюда три выигрыша:
- не создаётся объект `Function` на каждую лямбду и нет лишнего вызова — поэтому `inline` у `map`, `filter`, `let`, `use`;
- `return` внутри лямбды выходит из внешней функции (нелокальный возврат);
- становится возможен `reified`.

**Когда не ставить:**
- у функции нет параметров-лямбд и нет `reified` — выигрыша нет, IDE предупредит, а байткод раздуется;
- функция большая и вызывается из многих мест — тело копируется в каждое;
- рекурсия — встроить нельзя;
- публичная `inline`-функция не может обращаться к `private`-членам (только к `@PublishedApi internal`).

Модификаторы для лямбд: `noinline` — эту лямбду не встраивать (нужно сохранить её в поле или передать дальше); `crossinline` — встраивать, но запретить нелокальный `return` (лямбда вызывается из другого контекста, например из `Runnable`).
</details>

## Блиц: Sequence, extension и open

Вопросы с собеседований: показывают код и спрашивают, что выведет или в чём разница.

<details><summary>1. list.map { … }.filter { … }.map { … } и list.asSequence().map { … }.filter { … }.map { … }.toList() — в чём разница? Когда брать Sequence?</summary>

- **Цепочка над `List`** — жадная: каждая операция сразу проходит весь список и **создаёт новый список**. Три операции — три промежуточных списка.
- **`Sequence`** — ленивая, как Java Stream: промежуточные операции ничего не делают до терминальной (`toList`, `first`, `count`), элементы проходят цепочку **по одному**, промежуточных списков нет. `first { … }` остановится на первом подходящем элементе.

Когда `Sequence`: большая коллекция и длинная цепочка, есть ранняя остановка (`first`, `take`), или источник бесконечный (`generateSequence`). Для маленьких коллекций и одной-двух операций обычный `List` быстрее: у `Sequence` свои накладные расходы.
</details>

<details><summary>2. open class Shape; class Rectangle : Shape(); fun Shape.getName() = "Shape"; fun Rectangle.getName() = "Rectangle"; fun printName(s: Shape) = println(s.getName()); printName(Rectangle()) — что выведет?</summary>

**`Shape`.** Extension-функция — это статический метод, где получатель — первый параметр. Какую функцию вызвать, компилятор решает **по объявленному типу** переменной (`s: Shape`), а не по реальному объекту. Extension не переопределяются и не полиморфны. Если нужна полиморфность — обычный `open fun` в классе и `override`.

Подвох: если у класса есть **член** с той же сигнатурой, всегда побеждает член, а не extension.
</details>

<details><summary>3. Можно ли создать экземпляр open class Shape? Почему без open от него не унаследоваться?</summary>

- **Можно:** `open` разрешает наследование, но не делает класс абстрактным. Пустой класс получает конструктор по умолчанию. Запретить создание — `abstract class`.
- **Без `open` нельзя наследоваться:** в Kotlin классы и методы **`final` по умолчанию**. Отсюда плагин `kotlin-spring` (all-open): Spring создаёт прокси-наследников через CGLIB для `@Transactional`, `@Configuration`, `@Cacheable`, и без `open` прокси не создать ([раздел про Spring](#kotlin-и-spring--jpa--подводные-камни)).
</details>

<details><summary>4. Как посчитать сумму PAID по покупателям при дублях? Что вернёт distinctBy { it.id }.groupBy { it.id }?</summary>

У покупателя 100 заказы 1 на 500 и 2 на 300. Заказ 2 повторён с теми же данными. После удаления дублей группировка по id заказа создаст две группы по одной записи. Для суммы 800 нужна одна группа по customerId. Фильтр `amount.compareTo(BigDecimal.ZERO) == 0` оставит только нулевые суммы. Достаточно проверить статус PAID до группировки, даже если у оплаченного заказа сумма ноль.

```kotlin
fun calculateTotalSpent(orders: List<Order>): Map<Long, BigDecimal> =
    orders.asSequence()
        .filter { it.status == OrderStatus.PAID }
        .distinctBy { it.id }
        .groupingBy { it.customerId }
        .fold(BigDecimal.ZERO) { sum, order -> sum + order.amount }
```

Для хеш-коллекций ожидаемое время O(n). Память O(u + c) на ключи u уникальных оплаченных заказов и суммы c покупателей. Обычный groupBy строит списки заказов, повторный asSequence их создание уже не отменяет.
</details>

<details><summary>5. Чем groupBy отличается от groupingBy + fold? Поможет ли asSequence после groupBy?</summary>

Пусть после фильтрации и удаления дублей остались заказы A(100, 500), B(100, 300), C(300, 1000). В скобках указаны покупатель и сумма.

| Прочитан заказ | groupBy хранит ссылки на заказы | groupingBy + fold хранит текущие суммы |
|---|---|---|
| A | 100 → [A] | 100 → 500 |
| B | 100 → [A, B] | 100 → 800 |
| C | 100 → [A, B], 300 → [C] | 100 → 800, 300 → 1000 |

Для Sequence вызов groupBy сразу потребляет источник и возвращает Map ключей и списков. Если нужны сами заказы, это удобно. Повторный asSequence делает ленивыми последующие шаги, но списки уже созданы. Для преобразования только значений карты подойдёт mapValues.

Вызов groupingBy создаёт объект Grouping с источником и правилом выбора ключа. Обход запускает fold. Для каждого нового покупателя сумма начинается с нуля. Для одного покупателя с миллионом заказов на этапе суммирования достаточно одной текущей суммы. Во всей цепочке distinctBy всё ещё хранит уникальные идентификаторы.
</details>

<details><summary>6. Как за один проход выбрать последний успешный платёж каждого клиента? При равном времени побеждает больший id.</summary>

Проверка — два SUCCESS одного клиента с одним временем и id 10, 20. В обоих порядках входа ожидаем 20. Более поздний FAILED игнорируем. Если успешных платежей нет, результат пуст. maxByOrNull по одному createdAt при равенстве оставляет первый максимум. В варианте с groupBy достаточно заменить последующие map и toMap на mapValues { (_, group) -> group.maxWith(byTimeThenId) }. Группы непустые.

```kotlin
fun getLastSuccessfulPayments(payments: List<Payment>): Map<Long, Payment> {
    val byTimeThenId = compareBy<Payment> { it.createdAt }.thenBy { it.id }
    return payments.asSequence()
        .filter { it.status == PaymentStatus.SUCCESS }
        .groupingBy { it.customerId }
        .reduce { _, best, next -> maxOf(best, next, byTimeThenId) }
}
```

Первый платёж каждой группы становится её текущим максимумом. Для следующих сравниваем время, затем id. Аналог на Java 17 для record Payment с Long id и customerId, со стандартными импортами java.util и java.util.function.

```java
Map<Long, Payment> getLastSuccessfulPayments(List<Payment> payments) {
    var order = Comparator.comparing(Payment::createdAt).thenComparing(Payment::id);
    Map<Long, Payment> result = new HashMap<>();
    for (Payment p : payments) {
        if (p.status() == PaymentStatus.SUCCESS) {
            result.merge(p.customerId(), p, BinaryOperator.maxBy(order));
        }
    }
    return result;
}
```

В обоих вариантах ожидаемое время O(n), память O(k) для k клиентов с успешными платежами. Списки всех платежей не создаются.
</details>

<details><summary>7. Как выбрать лучший товар каждой категории по рейтингу, затем цене и id, сохранив categoryId в качестве ключа?</summary>

Сначала назови смысл ключа. Одна запись на категорию, поэтому groupBy использует categoryId. После группировки ключи уже правильные. Метод mapValues заменяет каждый список одним товаром, сохраняя ключ. Вызов .values отбросил бы ключи, и их пришлось бы восстанавливать.

```kotlin
fun getBestProducts(products: List<Product>): Map<Long, Product> =
    products.groupBy { it.categoryId }
        .mapValues { (_, group) ->
            group.maxWith(compareBy(Product::rating, Product::price, Product::id))
        }
```

Проверка — у категории 100 два товара с id 1 и 2. Если победил второй, в результате ключ 100, значение — товар 2. Перестановка входных строк не должна менять победителя.
</details>

<details><summary>8. Начислить 5% за каждый заказ. Почему round(MathContext(2)) и округление после sumOf искажают результат?</summary>

Событие содержит eventId, orderId, customerId, type и amount. Для каждого уникального заказа возможны одна покупка и один полный возврат. Дубли событий идентичны, порядок произвольный. За возвраты без покупки бонусов нет. Нулевые итоги исключаем.

```kotlin
fun calculateBonuses(events: List<BonusEvent>): Map<Long, BigDecimal> {
    val rate = BigDecimal("0.05")
    return events.asSequence()
        .distinctBy { it.eventId }
        .groupBy { it.orderId }
        .values
        .filter { group -> group.none { it.type == EventType.REFUND } }
        .flatten()
        .groupBy { it.customerId }
        .mapValues { (_, purchases) ->
            purchases.sumOf { it.amount.multiply(rate).setScale(2, RoundingMode.HALF_UP) }
        }
        .filterValues { it.signum() != 0 }
}
```

- MathContext(2, HALF_UP) оставляет две значащие цифры. Бонус 123.4600 станет 120. Для двух знаков после запятой нужен setScale(2, HALF_UP).
- Два заказа по 0.10 дают по 0.005 до округления, затем по 0.01. Итого 0.02. Если сначала сложить покупки, выйдет 0.01.
- Единственная покупка на 0.01 даёт 0.00. Проверяй signum(), поскольку BigDecimal.equals учитывает scale и 0.00 не равен BigDecimal.ZERO по equals.
</details>
