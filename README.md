## Q1. Copies, references and scope functions

### (a) Exact output of the program (8 lines)
```text
400
false
true
[AMIN!, NONE, ZARINA!]
Final
Book(title=Final, pages=15)
-1
2
```

### (b) Why changing `c.pages` changed `a.pages`, while changing `b.pages` did not
* `val b = a.copy()` creates a shallow copy—a brand-new `Book` instance in memory with the same property values—so mutating `b` does not affect `a`.
* `val c = a` copies only the reference to the exact same object in memory, meaning both `a` and `c` point to the same `Book` instance.

### (c) Extension function `shoutAll()`
```kotlin
fun List<String?>.shoutAll(): List<String> =
    this.filterNotNull().map { it.shout() }
```
*(Alternative: `mapNotNull { it?.shout() }`)*

### (d) Best-fitting scope functions
1. **`apply`** — It receives the newly created object as `this` and returns the object itself, allowing clean property initialization right after instantiation.
2. **`let`** — Combined with the safe-call operator (`?.let { ... }`), it executes the lambda block only when the receiver is non-null, passing the unwrapped value as `it`.
3. **`also`** — It passes the object as `it` and returns the unmodified object itself, making it ideal for side effects like logging inside a call chain.

### (e) Does `val list = mutableListOf(1); list.add(2)` compile?
Yes, it compiles. The `val` keyword makes the **reference** immutable (you cannot reassign `list = mutableListOf(3)`), but it does not prevent mutating the internal state of the underlying `MutableList` object that the reference points to.

---

## Q2. A messy feature branch

### (a) Squashing the three commits into one
```bash
git reset --soft HEAD~3
git commit -m "feat: add login form"
```
*(Alternative: `git rebase -i HEAD~3`, mark the top two commits as `squash` / `s`, and set the commit message to `feat: add login form`).*

### (b) Resolving the merge conflict
* `<string name="login_title">Sign in</string>` comes from your current branch (`HEAD` / `feature/login`), while `<string name="login_title">Log in</string>` comes from `main`.
* **Final content of `res/values/strings.xml`:**
```xml
<string name="login_title">Sign in</string>
```
* **Commands to finish the merge:**
```bash
git add res/values/strings.xml
git commit -m "Merge branch 'main' into feature/login"
```

### (c) Using `--amend` + force push on the shared `develop` branch
No, you should not do this. Because `develop` is a shared branch, rewriting commit history (`--amend` followed by `git push --force`) changes the commit hash and breaks the Git history for teammates who may have already pulled that commit and based their work on it.

### (d) Pull request closing line and `gh` command
* **Line in PR description:**
  `Closes #42, closes #17`
* **GitHub CLI command:**
  ```bash
  gh pr create --title "feat: add login form" --body "Closes #42, closes #17"
  ```

### (e) Tracking the 40 MB `libs/sdk.aar` file with Git LFS
* **Why not commit it normally:** Standard Git stores a full copy of every version of a binary file in the repository history, causing the repo size to bloat rapidly and slowing down clones and fetches for all developers.
* **Commands to store it with Git LFS:**
```bash
git lfs install
git lfs track "libs/sdk.aar"
git add .gitattributes libs/sdk.aar
git commit -m "chore: track sdk.aar with Git LFS"
```

---

## Q3. The counter that forgets

### (a) What the screen shows after tapping "Add" five times and why
The screen still displays `count = 0`. Because `var count = 0` is not wrapped in `remember { mutableStateOf(0) }`, Compose does not observe changes to it to trigger recomposition, and any recomposition (such as typing in the `TextField`) re-executes the composable and resets `count` back to `0`.

### (b) What happens to `"Amin"` on rotation and the fix
The text disappears and resets to `""` because `remember` preserves state across recompositions, but loses it when the `Activity` is destroyed and recreated on a configuration change (screen rotation).  
**Fix:** Replace `remember` with `rememberSaveable`.

### (c) Splitting into stateless `CounterContent` and stateful `CounterScreen`
```kotlin
@Composable
fun CounterContent(
    name: String,
    count: Int,
    onNameChange: (String) -> Unit,
    onAdd: () -> Unit
) {
    Column {
        TextField(value = name, onValueChange = onNameChange)
        Text("Hello $name, count = $count")
        Button(onClick = onAdd) { Text("Add") }
    }
}

@Composable
fun CounterScreen() {
    var count by rememberSaveable { mutableIntStateOf(0) }
    var name by rememberSaveable { mutableStateOf("") }

    CounterContent(
        name = name,
        count = count,
        onNameChange = { name = it },
        onAdd = { count++ }
    )
}
```

### (d) `@Preview` for `CounterContent`
```kotlin
@Preview(showBackground = true)
@Composable
fun CounterContentPreview() {
    CounterContent(
        name = "Amin",
        count = 5,
        onNameChange = {},
        onAdd = {}
    )
}
```
The original function cannot be previewed with the same ease because its state is encapsulated internally (and in real-world apps, stateful composables typically depend on a `ViewModel` or repositories that cannot be instantiated in the preview environment), preventing you from injecting arbitrary test states from the outside.

### (e) Moving state into `CounterViewModel` with `StateFlow`
```kotlin
data class CounterUiState(
    val name: String = "",
    val count: Int = 0
)

class CounterViewModel : ViewModel() {
    private val _uiState = MutableStateFlow(CounterUiState())
    val uiState: StateFlow<CounterUiState> = _uiState.asStateFlow()

    fun onNameChange(newName: String) {
        _uiState.update { it.copy(name = newName) }
    }

    fun onAdd() {
        _uiState.update { it.copy(count = it.count + 1) }
    }
}
```
**Line collecting the state in the screen:**
```kotlin
val state by viewModel.uiState.collectAsStateWithLifecycle()
```

---

## Q4. Loading, success, error

### (a) Two impossible states that `ScreenState` allows
1. Simultaneously loading and showing an error: `ScreenState(isLoading = true, error = "Network error")`.
2. Simultaneously showing an error and loaded user data (or loading while an error is still displayed): `ScreenState(isLoading = false, error = "Failed", users = listOf(User(1, "Alice")))`.

### (b) Sealed interface `UserUiState`
```kotlin
sealed interface UserUiState {
    data object Loading : UserUiState
    data class Success(val users: List<User>) : UserUiState
    data class Error(val message: String) : UserUiState
}
```

### (c) `UserViewModel` implementation
```kotlin
class UserViewModel(
    private val repository: UserRepository
) : ViewModel() {

    private val _uiState = MutableStateFlow<UserUiState>(UserUiState.Loading)
    val uiState: StateFlow<UserUiState> = _uiState.asStateFlow()

    fun load() {
        _uiState.value = UserUiState.Loading
        viewModelScope.launch {
            _uiState.value = when (val result = repository.getUsers()) {
                is ApiResult.Success -> UserUiState.Success(result.data)
                is ApiResult.Failure -> UserUiState.Error(result.message)
            }
        }
    }
}
```

### (d) `UserScreen` with exhaustive `when`
```kotlin
@Composable
fun UserScreen(state: UserUiState) {
    when (state) {
        is UserUiState.Loading -> {
            CircularProgressIndicator()
        }
        is UserUiState.Success -> {
            LazyColumn {
                items(state.users) { user ->
                    Text(text = user.name)
                }
            }
        }
        is UserUiState.Error -> {
            Text(text = state.message)
        }
    }
}
```

### (e) Adding `data object Empty : UserUiState` and why an `enum` is not enough
* **What happens to `when` and why it's useful:** The compiler immediately flags a compile-time error in `UserScreen`'s `when` block because the `UserUiState.Empty` branch is missing. This is useful because it forces developers to handle every possible UI state exhaustively at compile time, preventing unhandled states at runtime.
* **Why an `enum` is not enough:** Enum constants cannot carry distinct, strongly-typed payloads per state (such as `List<User>` only for `Success` and `String` only for `Error`).

---

## Q5. A ViewModel that knows too much

### (a) Three problems from a Clean Architecture perspective
1. **Violation of Single Responsibility Principle (SRP):** The `ViewModel` handles UI state, network fetching, and local database caching all in one place.
2. **Tight coupling to framework/data details:** The presentation layer directly depends on Retrofit (`ProfileDto`) and Room (`ProfileEntity`) implementation details.
3. **Poor testability:** You cannot unit-test `ProfileViewModel` without mocking or providing both network (`ProfileApi`) and database (`ProfileDao`) dependencies.

### (b) Layer assignment and dependency direction
* **Presentation:** `ProfileViewModel`
* **Domain:** `Profile`, `ProfileRepository` (interface), `GetProfileUseCase`
* **Data:** `ProfileRepositoryImpl`, `ProfileApi`, `ProfileDao`, `ProfileDto`

**Dependency direction:** Dependencies point strictly **inward** toward the `Domain` layer. `Domain` has zero dependencies on other layers, while both `Presentation` and `Data` depend on `Domain` (Dependency Inversion Principle).

### (c) Domain layer pieces
```kotlin
data class Profile(
    val id: Int,
    val name: String
)

interface ProfileRepository {
    suspend fun getProfile(id: Int): Profile
}

class GetProfileUseCase(
    private val repository: ProfileRepository
) {
    suspend operator fun invoke(id: Int): Profile = repository.getProfile(id)
}
```

### (d) `ProfileRepositoryImpl` and mapper functions
```kotlin
fun ProfileDto.toEntity() = ProfileEntity(id = id, fullName = fullName)
fun ProfileDto.toDomain() = Profile(id = id, name = fullName)
fun ProfileEntity.toDomain() = Profile(id = id, name = fullName)

class ProfileRepositoryImpl(
    private val api: ProfileApi,
    private val dao: ProfileDao
) : ProfileRepository {

    override suspend fun getProfile(id: Int): Profile {
        return try {
            val dto = api.getProfile(id)
            dao.insert(dto.toEntity())
            dto.toDomain()
        } catch (e: IOException) {
            dao.getById(id).toDomain()
        }
    }
}
```

### (e) Testing `GetProfileUseCase` without Android or network
* **Technique:** Use a **test double** (a `FakeProfileRepository` or a mock via MockK/Mockito) together with `runTest` from `kotlinx-coroutines-test`.
* **Principle:** **Dependency Inversion Principle (DIP)** — `GetProfileUseCase` depends only on the `ProfileRepository` abstraction rather than concrete network or database implementations.

---

## Q6. Three broken side effects

### (a) `Timer` bug and fix
* **Which lambda is called:** The **initial (stale)** `onTimeout` lambda passed during the first composition is called. Because the `LaunchedEffect` key (`Unit`) never changes, the coroutine does not restart and continues holding the captured reference to the first lambda.
* **Fix (using `rememberUpdatedState`):**
```kotlin
@Composable
fun Timer(onTimeout: () -> Unit) {
    val currentOnTimeout by rememberUpdatedState(onTimeout)
    LaunchedEffect(Unit) {
        delay(5000)
        currentOnTimeout()
    }
}
```

### (b) `ScreenLogger` bug and fix
* **What goes wrong after 10 recompositions:** Every recomposition creates and registers a new `LifecycleEventObserver` without removing previous ones. After 10 recompositions, 10 duplicate observers are attached, firing `log` 10 times per lifecycle event and causing a memory leak.
* **Fix (using `DisposableEffect`):**
```kotlin
@Composable
fun ScreenLogger(owner: LifecycleOwner, log: (String) -> Unit) {
    val currentLog by rememberUpdatedState(log)
    DisposableEffect(owner) {
        val observer = LifecycleEventObserver { _, event ->
            currentLog(event.name)
        }
        owner.lifecycle.addObserver(observer)
        onDispose {
            owner.lifecycle.removeObserver(observer)
        }
    }
}
```

### (c) `ScrollToTop` bug and fix
* **What is the problem:** Reading `listState.firstVisibleItemIndex` directly inside the composable body forces `ScrollToTop` to recompose on every single scroll frame, even when the resulting boolean `show` has not changed.
* **Fix (using `derivedStateOf`):**
```kotlin
@Composable
fun ScrollToTop(listState: LazyListState) {
    val show by remember {
        derivedStateOf { listState.firstVisibleItemIndex > 0 }
    }
    if (show) {
        Button(onClick = { /* scroll to item 0 */ }) { Text("Top") }
    }
}
```

### (d) Scrolling to the top on button click
```kotlin
val scope = rememberCoroutineScope()

Button(onClick = {
    scope.launch {
        listState.animateScrollToItem(0)
    }
}) { Text("Top") }
```
* **API used & why `LaunchedEffect` is wrong:** `rememberCoroutineScope()` provides a composition-aware `CoroutineScope` safe for launching coroutines from event callbacks. `LaunchedEffect` is a composable function meant for running side effects tied to composition lifecycle/keys and cannot be invoked inside an `onClick` lambda.

### (e) `LaunchedEffect(userId)` log output
**2 log lines** are written: `"a"` followed by `"b"`.
1. Initial composition with `"a"` launches the effect $\rightarrow$ logs `"a"`.
2. Recomposition with the same key `"a"` skips restarting the effect $\rightarrow$ logs nothing.
3. Recomposition with the new key `"b"` cancels the previous effect and runs a new one $\rightarrow$ logs `"b"`.

---

## Q7. Camera permission done right

### (a) Four missing pieces in the permission flow
1. Checking if the permission is already granted (`ContextCompat.checkSelfPermission`) before launching a request.
2. Checking `shouldShowRequestPermissionRationale` and displaying an educational UI explaining why the camera is needed.
3. Handling permanent denial ("Don't ask again") by guiding the user to the app's system Settings screen.
4. Re-checking the permission status when the user returns from system Settings (`ON_RESUME`).

### (b) Rewritten click handler
```kotlin
Button(onClick = {
    val permission = Manifest.permission.CAMERA
    when {
        ContextCompat.checkSelfPermission(context, permission) ==
            PackageManager.PERMISSION_GRANTED -> {
            openCamera()
        }
        ActivityCompat.shouldShowRequestPermissionRationale(activity, permission) -> {
            showRationale()
        }
        else -> {
            launcher.launch(permission)
        }
    }
}) {
    Text("Scan")
}
```

### (c) Handling denial states and returning from Settings
1. **After the first denial:** On the next tap, `shouldShowRequestPermissionRationale` returns `true`. The app should display a clear rationale dialog explaining why camera access is required, with a button to re-trigger the permission prompt.
2. **After the second denial (system dialog suppressed):** The system will no longer show the permission prompt. The app should display a dialog directing the user to open the app's system Settings (`Settings.ACTION_APPLICATION_DETAILS_SETTINGS`).
3. **After granting permission in Settings and returning:** The app should re-verify `checkSelfPermission` and proceed to open the camera (or update the UI state). The lifecycle event used to detect returning to the screen is **`Lifecycle.Event.ON_RESUME`**.

### (d) Permission classification and optional camera manifest declaration
* `INTERNET` — **normal**
* `CAMERA` — **runtime** (dangerous)
* `SYSTEM_ALERT_WINDOW` — **special**
* `VIBRATE` — **normal**
* **If the camera is optional:** Add the following tag to `AndroidManifest.xml` so Google Play does not filter out devices without a camera:
  ```xml
  <uses-feature android:name="android.hardware.camera" android:required="false" />
  ```

### (e) Implications of "Only this time" and auto-reset permissions (Android 11+)
Permissions can be revoked by the system at any point between sessions or while the app is in the background. Therefore, your code must never cache permission grants in memory or `SharedPreferences`—it must always check `ContextCompat.checkSelfPermission` dynamically right before performing the camera action and on `ON_RESUME`.

---

## Q8. What does the coroutine print?

### (a) Exact output of Program 1 (8 lines)
```text
A
F
B
D
E
42
C
G
```

### (b) Exact output of Program 2 (5 lines) and why `cleanup` is printed
```text
tick 0
tick 1
tick 2
cleanup
done
```
**Why `cleanup` is printed:** At 250 ms, `job.cancelAndJoin()` cancels the coroutine while it is suspended inside the third `delay(100)`. Because `delay` is cancellable, it throws a `CancellationException`, unwinding the `try` block and executing the `finally` block before the coroutine terminates.

### (c) Program 3 execution time and parallel rewrite
* **Original execution time:** Approximately **2 seconds** (2000 ms), because `loadUser()` and `loadPosts()` run sequentially.
* **Parallel rewrite (new execution time: ~1 second / 1000 ms):**
```kotlin
fun main() = runBlocking {
    val userDeferred = async { loadUser() }
    val postsDeferred = async { loadPosts() }
    println("${userDeferred.await()} ${postsDeferred.await()}")
}
```

### (d) Choosing the right dispatcher
1. A Room query with a blocking DAO function $\rightarrow$ **`Dispatchers.IO`**
2. Sorting a list of 1 million items $\rightarrow$ **`Dispatchers.Default`**
3. Updating the UI state $\rightarrow$ **`Dispatchers.Main`**

### (e) What is wrong with `try { launch { error("x") } } catch (e: Exception) { }`
* **What is wrong:** `launch` schedules the coroutine asynchronously and returns immediately, exiting the `try-catch` block before `error("x")` is ever executed. Additionally, uncaught exceptions in child coroutines propagate up to the parent `Job` and crash the app.
* **Where to handle it:** Either place the `try-catch` block **inside** the `launch { try { ... } catch (e: Exception) { ... } }` body, or attach a `CoroutineExceptionHandler` to the root coroutine scope.

---

## Q9. Todos from the network, cached in Room

### (a) `TodoApi` and `TodoDto`
```kotlin
data class TodoDto(
    val id: Int,
    val title: String,
    val done: Boolean
)

data class CreateTodoRequest(val title: String)

interface TodoApi {
    @GET("todos")
    suspend fun getTodos(@Query("userId") userId: Int): List<TodoDto>

    @GET("todos/{id}")
    suspend fun getTodoById(@Path("id") id: Int): TodoDto

    @POST("todos")
    suspend fun createTodo(@Body body: CreateTodoRequest): TodoDto
}
```
* **Base URL requirement:** The Retrofit base URL (`https://api.example.com/v1/`) **must end with a trailing slash (`/`)**, while relative endpoint paths in annotations (`todos`) must not start with one.

### (b) `TodoEntity` and `TodoDao`
```kotlin
@Entity(tableName = "todos")
data class TodoEntity(
    @PrimaryKey val id: Int,
    val title: String,
    val done: Boolean
)

@Dao
interface TodoDao {
    @Query("SELECT * FROM todos")
    fun observeAll(): Flow<List<TodoEntity>>

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun insertAll(list: List<TodoEntity>)
}
```

### (c) `AppDatabase` and singleton builder
```kotlin
@Database(entities = [TodoEntity::class], version = 1)
abstract class AppDatabase : RoomDatabase() {
    abstract fun todoDao(): TodoDao
}

// Singleton creation line:
val db = Room.databaseBuilder(context.applicationContext, AppDatabase::class.java, "todos.db").build()
```

### (d) `TodoRepository` implementation
```kotlin
data class Todo(val id: Int, val title: String, val done: Boolean)

class TodoRepository(
    private val api: TodoApi,
    private val dao: TodoDao
) {
    val todos: Flow<List<Todo>> = dao.observeAll().map { entities ->
        entities.map { Todo(it.id, it.title, it.done) }
    }

    suspend fun refresh(userId: Int) {
        try {
            val remoteTodos = api.getTodos(userId)
            val entities = remoteTodos.map { TodoEntity(it.id, it.title, it.done) }
            dao.insertAll(entities)
        } catch (e: IOException) {
            // Swallow network errors so offline cached data remains visible
        }
    }
}
```

### (e) Database migration to version 2
* **What happens if you only change the entity:** At runtime, Room detects a schema identity hash mismatch and crashes the app with an `IllegalStateException`.
* **SQL Migration and registration:**
```kotlin
val MIGRATION_1_2 = object : Migration(1, 2) {
    override fun migrate(db: SupportSQLiteDatabase) {
        db.execSQL("ALTER TABLE todos ADD COLUMN priority INTEGER NOT NULL DEFAULT 0")
    }
}

// Registering the migration:
Room.databaseBuilder(context.applicationContext, AppDatabase::class.java, "todos.db")
    .addMigrations(MIGRATION_1_2)
    .build()
```

---

## Q10. Hilt: nothing is wired

### (a) Six problems preventing Hilt from building or making it inefficient
1. `ShopApp` is missing the `@HiltAndroidApp` annotation.
2. `MainActivity` is missing the `@AndroidEntryPoint` annotation.
3. `UserViewModel` is missing the `@HiltViewModel` annotation.
4. `provideOkHttp()` in `NetworkModule` is missing the `@Provides` annotation.
5. `provideOkHttp()` and `provideRetrofit()` lack `@Singleton`, causing Hilt to instantiate new heavy `OkHttpClient` and `Retrofit` instances on every injection.
6. There are no Hilt bindings/providers for `UserApi` (via `retrofit.create(...)`) or for binding `UserRepositoryImpl` to the `UserRepository` interface.

### (b) Fixed classes and Hilt modules
```kotlin
@HiltAndroidApp
class ShopApp : Application()

@AndroidEntryPoint
class MainActivity : ComponentActivity() {
    @Inject lateinit var analytics: Analytics
}

@HiltViewModel
class UserViewModel @Inject constructor(
    private val repository: UserRepository
) : ViewModel()

@Module
@InstallIn(SingletonComponent::class)
object NetworkModule {
    @Provides
    @Singleton
    fun provideOkHttp(): OkHttpClient = OkHttpClient()

    @Provides
    @Singleton
    fun provideRetrofit(client: OkHttpClient): Retrofit =
        Retrofit.Builder()
            .baseUrl("https://api.example.com/")
            .client(client)
            .build()
}

@Module
@InstallIn(SingletonComponent::class)
abstract class UserModule {
    @Binds
    @Singleton
    abstract fun bindUserRepository(impl: UserRepositoryImpl): UserRepository

    companion object {
        @Provides
        @Singleton
        fun provideUserApi(retrofit: Retrofit): UserApi =
            retrofit.create(UserApi::class.java)
    }
}
```

### (c) Providing and using two `OkHttpClient` bindings with Qualifiers
```kotlin
@Qualifier
@Retention(AnnotationRetention.BINARY)
annotation class AuthOkHttpClient

@Qualifier
@Retention(AnnotationRetention.BINARY)
annotation class PublicOkHttpClient

// Declaration in module:
@Provides
@Singleton
@AuthOkHttpClient
fun provideAuthOkHttp(authInterceptor: Interceptor): OkHttpClient =
    OkHttpClient.Builder().addInterceptor(authInterceptor).build()

@Provides
@Singleton
@PublicOkHttpClient
fun providePublicOkHttp(): OkHttpClient = OkHttpClient()

// Usage at injection site:
@Provides
@Singleton
fun provideAuthRetrofit(@AuthOkHttpClient client: OkHttpClient): Retrofit =
    Retrofit.Builder().baseUrl("https://api.example.com/").client(client).build()
```

### (d) Getting `UserViewModel` inside a Composable
```kotlin
val viewModel: UserViewModel = hiltViewModel()
```

### (e) Replacing the production module in an instrumented test
Use the **`@TestInstallIn`** annotation:
```kotlin
@Module
@TestInstallIn(
    components = [SingletonComponent::class],
    replaces = [UserModule::class]
)
abstract class FakeUserModule {
    @Binds
    @Singleton
    abstract fun bindUserRepository(fake: FakeUserRepository): UserRepository
}
```
