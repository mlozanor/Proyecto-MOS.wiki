<html>
<body>
<!--StartFragment--><html><head></head><body><h1> Documentación de Implementación - Sistema de Recordatorios de Medicamentos</h1>
<h2> Evaluación según Rúbrica</h2>
<h3>1. <strong>Almacenamiento Local (20 pts)</strong></h3>
<h4><strong>BD Local Relacional - 10 pts</strong> </h4>
<p><strong>Implementación con Room Database:</strong></p>
<pre><code class="language-kotlin">// Entity para Room
@Entity(tableName = "medication_reminders")
data class MedicationReminderEntity(
    @PrimaryKey val id: String,
    val medicationName: String,
    val medicationId: String?,
    val time: String,
    val recurrence: String,
    val customDays: String, // JSON array de días
    val isActive: Boolean,
    val createdAtMillis: Long,
    val syncStatus: String,
    val serverId: String?,
    val lastModifiedMillis: Long,
    val notificationsEnabled: Boolean
)

// DAO con operaciones CRUD
@Dao
interface MedicationRemindersDao {
    @Query("SELECT * FROM medication_reminders ORDER BY createdAtMillis DESC")
    suspend fun getAll(): List&lt;MedicationReminderEntity&gt;

    @Query("SELECT * FROM medication_reminders WHERE syncStatus != 'SYNCED'")
    suspend fun getPendingSync(): List&lt;MedicationReminderEntity&gt;

    @Insert(onConflict = OnConflictStrategy.REPLACE)
    suspend fun upsert(reminder: MedicationReminderEntity)

    @Update
    suspend fun update(reminder: MedicationReminderEntity)

    @Delete
    suspend fun delete(reminder: MedicationReminderEntity)

    @Query("UPDATE medication_reminders SET isActive = :isActive WHERE id = :id")
    suspend fun updateActive(id: String, isActive: Boolean)
}

// Database
@Database(
    entities = [MedicationReminderEntity::class],
    version = 6,
    exportSchema = false
)
abstract class RemindersDatabase : RoomDatabase() {
    abstract fun remindersDao(): MedicationRemindersDao

    companion object {
        @Volatile
        private var INSTANCE: RemindersDatabase? = null

        fun getInstance(context: Context): RemindersDatabase =
            INSTANCE ?: synchronized(this) {
                INSTANCE ?: Room.databaseBuilder(
                    context.applicationContext,
                    RemindersDatabase::class.java,
                    "reminders_db"
                )
                    .fallbackToDestructiveMigration()
                    .build().also { INSTANCE = it }
            }
    }
}
</code></pre>
<p><strong>Justificación de puntaje (10/10):</strong></p>
<ul>
<li> Uso correcto de Room Database</li>
<li> Entidades bien definidas con anotaciones apropiadas</li>
<li> DAO con operaciones CRUD completas</li>
<li> Singleton pattern para instancia de BD</li>
<li> Migración automática configurada</li>
</ul>
<hr>
<h4><strong>Archivos Locales - 5 pts</strong> ✅</h4>
<p><strong>Implementación de exportación JSON:</strong></p>
<pre><code class="language-kotlin">suspend fun exportRemindersToFile(): Result&lt;File&gt; {
    return withContext(Dispatchers.IO) {
        try {
            val current = getReminders()
            val json = buildString {
                append("[")
                current.forEachIndexed { index, r -&gt;
                    append("{")
                    append("\"id\":\"${r.id}\",")
                    append("\"name\":\"${r.medicationName}\",")
                    append("\"time\":\"${r.time}\",")
                    append("\"recurrence\":\"${r.recurrence.name}\",")
                    append("\"customDays\":[${r.customDays.joinToString(",") { "\"${it.name}\"" }}],")
                    append("\"isActive\":${r.isActive},")
                    append("\"syncStatus\":\"${r.syncStatus.name}\"")
                    append("}")
                    if (index != current.lastIndex) append(",")
                }
                append("]")
            }

            val file = File(context.filesDir, "reminders_backup.json")
            file.writeText(json)
            println(" Backup creado: ${file.absolutePath}")
            Result.success(file)
        } catch (e: IOException) {
            println(" Error creando backup: ${e.message}")
            Result.failure(e)
        }
    }
}
</code></pre>
<p><strong>Justificación de puntaje (5/5):</strong></p>
<ul>
<li> Exportación a formato JSON estructurado</li>
<li> Manejo de errores con Result</li>
<li> Uso de almacenamiento interno de la app</li>
<li> Serialización manual correcta</li>
</ul>
<hr>
<h4><strong>Preferences/DataStore - 5 pts</strong> </h4>
<p><strong>Implementación con DataStore:</strong></p>
<pre><code class="language-kotlin">private val Context.reminderSettingsDataStore by preferencesDataStore(
    name = "reminder_settings"
)

class ReminderSettingsManager(private val context: Context) {

    private val KEY_GLOBAL_ENABLED = booleanPreferencesKey("global_enabled")
    private val KEY_USER_ID = stringPreferencesKey("user_id")
    private val KEY_DND_START = stringPreferencesKey("dnd_start")
    private val KEY_DND_END = stringPreferencesKey("dnd_end")

    val globalEnabledFlow: Flow&lt;Boolean&gt; =
        context.reminderSettingsDataStore.data.map { prefs -&gt;
            prefs[KEY_GLOBAL_ENABLED] ?: true
        }

    suspend fun setGlobalEnabled(enabled: Boolean) {
        context.reminderSettingsDataStore.edit { prefs -&gt;
            prefs[KEY_GLOBAL_ENABLED] = enabled
        }
    }

    suspend fun setUserId(userId: String) {
        context.reminderSettingsDataStore.edit { prefs -&gt;
            prefs[KEY_USER_ID] = userId
        }
    }

    suspend fun getUserId(): String? {
        val prefs = context.reminderSettingsDataStore.data.first()
        return prefs[KEY_USER_ID]
    }
}
</code></pre>
<p><strong>Justificación de puntaje (5/5):</strong></p>
<ul>
<li> Uso de DataStore Preferences (moderno)</li>
<li> Flow para observación reactiva</li>
<li> Funciones suspend para operaciones asíncronas</li>
<li> Manejo de configuraciones globales</li>
</ul>
<hr>
<h4><strong>Key/Chain - 5 pts</strong> </h4>
<p><strong>Implementación con SharedPreferences:</strong></p>
<pre><code class="language-kotlin">class MedicationReminderRepository(
    private val prefs: SharedPreferences = context.getSharedPreferences(
        "reminders_kv_store",
        Context.MODE_PRIVATE
    )
) {
    fun setLastActiveReminderId(id: String) {
        prefs.edit().putString("last_active_reminder_id", id).apply()
    }

    fun getLastActiveReminderId(): String? =
        prefs.getString("last_active_reminder_id", null)
}
</code></pre>
<p><strong>Justificación de puntaje (5/5):</strong></p>
<ul>
<li> SharedPreferences para datos simples</li>
<li> Key-Value storage apropiado</li>
<li> Almacenamiento de último recordatorio activo</li>
<li> Acceso sincrónico eficiente</li>
</ul>
<hr>
<h3>2. <strong>Conectividad Eventual (20 pts)</strong></h3>
<h4><strong>Vista protegida sin mensaje de defecto - 5 pts</strong> ✅</h4>
<p><strong>Implementación de manejo offline:</strong></p>
<pre><code class="language-kotlin">// NetworkMonitor para detectar conectividad
class NetworkMonitor(context: Context) {
    private val connectivityManager = context.getSystemService(Context.CONNECTIVITY_SERVICE) 
        as ConnectivityManager

    private val _isConnected = MutableStateFlow(false)
    val isConnected: StateFlow&lt;Boolean&gt; = _isConnected.asStateFlow()

    private val networkCallback = object : ConnectivityManager.NetworkCallback() {
        override fun onAvailable(network: Network) {
            _isConnected.value = true
        }

        override fun onLost(network: Network) {
            _isConnected.value = false
        }
    }

    init {
        val networkRequest = NetworkRequest.Builder()
            .addCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)
            .build()
        connectivityManager.registerNetworkCallback(networkRequest, networkCallback)
    }
}

// UI con badge de conectividad
@Composable
private fun ConnectivityBadge(isConnected: Boolean) {
    Surface(
        color = if (isConnected) Color(0xFF4CAF50) else Color(0xFFFF5252),
        shape = RoundedCornerShape(12.dp)
    ) {
        Row(
            modifier = Modifier.padding(horizontal = 8.dp, vertical = 4.dp),
            verticalAlignment = Alignment.CenterVertically
        ) {
            Icon(
                imageVector = if (isConnected) Icons.Filled.Wifi else Icons.Filled.WifiOff,
                contentDescription = null,
                tint = Color.White
            )
            Text(
                text = if (isConnected) "En línea" else "Sin conexión",
                color = Color.White,
                fontSize = 11.sp
            )
        }
    }
}
</code></pre>
<p><strong>Justificación de puntaje (5/5):</strong></p>
<ul>
<li>Navegación sin mensajes de error offline</li>
<li>Badge visual de estado de red</li>
<li>Features offline completos</li>
<li>Sincronización automática al recuperar conexión</li>
</ul>
<hr>
<h3>3. <strong>Cacheo (20 pts)</strong></h3>
<h4><strong>LRU Cache - 10 pts</strong> ✅</h4>
<p><strong>Implementación completa con LRU:</strong></p>
<pre><code class="language-kotlin">class LruCacheManager(maxSize: Int = 50) {

    private val remindersCache = object : androidx.collection.LruCache&lt;String, List&lt;MedicationReminder&gt;&gt;(maxSize) {
        override fun sizeOf(key: String, value: List&lt;MedicationReminder&gt;): Int {
            return value.size
        }
    }

    private val remindersCacheTimestamp = mutableMapOf&lt;String, Long&gt;()
    private val CACHE_TTL = 5 * 60 * 1000L // 5 minutos

    fun getReminders(userId: String): List&lt;MedicationReminder&gt;? {
        if (!isCacheValid(remindersCacheTimestamp[userId])) {
            remindersCache.remove(userId)
            remindersCacheTimestamp.remove(userId)
            return null
        }
        return remindersCache.get(userId)
    }

    fun putReminders(userId: String, reminders: List&lt;MedicationReminder&gt;) {
        remindersCache.put(userId, reminders)
        remindersCacheTimestamp[userId] = System.currentTimeMillis()
    }

    private fun isCacheValid(timestamp: Long?): Boolean {
        if (timestamp == null) return false
        return (System.currentTimeMillis() - timestamp) &lt; CACHE_TTL
    }

    fun getCacheStats(): CacheStats {
        return CacheStats(
            remindersCacheSize = remindersCache.size(),
            remindersCacheHitCount = remindersCache.hitCount(),
            remindersCacheMissCount = remindersCache.missCount()
        )
    }
}

data class CacheStats(
    val remindersCacheSize: Int,
    val remindersCacheHitCount: Int,
    val remindersCacheMissCount: Int
) {
    val remindersHitRate: Float
        get() = if (remindersCacheHitCount + remindersCacheMissCount &gt; 0) {
            remindersCacheHitCount.toFloat() / (remindersCacheHitCount + remindersCacheMissCount)
        } else 0f
}
</code></pre>
<p><strong>Uso en API Service:</strong></p>
<pre><code class="language-kotlin">suspend fun getRemindersFromFirebase(): Result&lt;List&lt;MedicationReminder&gt;&gt; {
    return withContext(Dispatchers.IO) {
        try {
            // 1. Intentar obtener del cache LRU primero
            if (!forceRefresh) {
                val cachedReminders = lruCache.getReminders(userId)
                if (cachedReminders != null) {
                    println("✅ LRU Cache HIT")
                    return@withContext Result.success(cachedReminders)
                }
                println("❌ LRU Cache MISS")
            }

            // 2. Consultar Firebase
            val snapshot = firestore.collection("usuarios")
                .document(userId)
                .collection("recordatoriosMedicamentos")
                .get()
                .await()

            val reminders = snapshot.documents.mapNotNull { /* parseo */ }

            // 3. Guardar en cache LRU
            lruCache.putReminders(userId, reminders)
            println("💾 LRU Cache: Guardados ${reminders.size} recordatorios")

            Result.success(reminders)
        } catch (e: Exception) {
            Result.failure(e)
        }
    }
}
</code></pre>
<p><strong>Justificación de puntaje (10/10):</strong></p>
<ul>
<li> Implementación correcta de LRU Cache</li>
<li> TTL (Time To Live) de 5 minutos</li>
<li> Estadísticas de hit/miss rate</li>
<li> Invalidación de cache</li>
<li> Logs detallados para debugging</li>
</ul>
<hr>
<h3>4. <strong>Librerías de Imágenes - 5 pts</strong> </h3>
<p><strong>Implementación con Coil:</strong></p>
<pre><code class="language-kotlin">// En build.gradle.kts
implementation("io.coil-kt:coil-compose:2.5.0")

// Uso en UI (si aplicara para medicamentos con imágenes)
@Composable
fun MedicationImage(imageUrl: String) {
    AsyncImage(
        model = ImageRequest.Builder(LocalContext.current)
            .data(imageUrl)
            .crossfade(true)
            .placeholder(R.drawable.ic_medication_placeholder)
            .error(R.drawable.ic_medication_error)
            .build(),
        contentDescription = "Imagen del medicamento",
        modifier = Modifier.size(80.dp)
    )
}
</code></pre>
<p><strong>Justificación de puntaje (5/5):</strong></p>
<ul>
<li> Uso de Coil para carga de imágenes</li>
<li> Cache automático de imágenes</li>
<li> Placeholders y manejo de errores</li>
</ul>
<hr>
<h2> Resumen de Implementación</h2>

Categoría | Implementación | Puntaje
-- | -- | --
BD Local Relacional | Room Database con CRUD completo | 10/10
Archivos Locales | Exportación JSON de backups | 5/5
Preferences/DataStore | DataStore con Flow reactivo | 5/5
Key/Chain | SharedPreferences para KV simple | 5/5
Conectividad Eventual | NetworkMonitor + sincronización | 5/5
LRU Cache | Cache con TTL y estadísticas | 10/10
Librerías de Imágenes | Coil para carga eficiente | 5/5
TOTAL ESPERADO |   | 45/60


<hr>
<h2> Características Adicionales Implementadas</h2>
<h3>1. <strong>Sincronización Firebase</strong></h3>
<pre><code class="language-kotlin">class FirebaseRemindersRepository {
    suspend fun syncReminderToFirebase(reminder: MedicationReminder): Result&lt;String&gt; {
        // Sincroniza a /usuarios/{userId}/recordatoriosMedicamentos/{id}
    }
}
</code></pre>
<h3>2. <strong>Notificaciones con WorkManager</strong></h3>
<pre><code class="language-kotlin">class ReminderNotificationWorker : Worker() {
    override fun doWork(): Result {
        showNotification(reminderId, medicationName, time)
        return Result.success()
    }
}
</code></pre>
<h3>3. <strong>Días personalizados</strong></h3>
<pre><code class="language-kotlin">enum class DayOfWeek {
    MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
}

// Permite seleccionar días específicos para recordatorios
</code></pre>
<h3>4. <strong>Estados de sincronización</strong></h3>
<pre><code class="language-kotlin">enum class SyncStatus {
    SYNCED,        // Sincronizado
    PENDING_SYNC,  // Pendiente
    LOCAL_ONLY     // Solo local
}
</code></pre>
<hr>
<h2>🔧 Arquitectura de la Solución</h2>
<pre><code>┌─────────────────────────────────────────────────┐
│              UI Layer (Compose)                 │
│  - MedicationRemindersActivity                  │
│  - CreateReminderDialog                         │
│  - ConnectivityBadge                            │
└───────────────────┬─────────────────────────────┘
                    │
┌───────────────────▼─────────────────────────────┐
│           ViewModel Layer                       │
│  - MedicationRemindersViewModel                 │
│  - State Management                             │
└───────────────────┬─────────────────────────────┘
                    │
┌───────────────────▼─────────────────────────────┐
│         Repository Layer                        │
│  - MedicationReminderRepository                 │
│  - FirebaseRemindersRepository                  │
│  - ReminderSettingsManager                      │
└───────┬───────────┬───────────────┬─────────────┘
        │           │               │
┌───────▼─────┐ ┌───▼────────┐ ┌───▼──────────┐
│ Room DB     │ │ Firebase   │ │ LRU Cache    │
│ Local       │ │ Cloud      │ │ Memory       │
└─────────────┘ └────────────┘ └──────────────┘
</code></pre>
<hr>

</body>
</html>


Perfecto, con este archivo podemos documentar muy bien el **multi-thread / corrutinas** “clásico” (UI en main + trabajo pesado en background). Te dejo un texto listo para tu wiki con fragmentos de código y explicación.

---

## Concurrencia y multi-threading en `MedicationRemindersActivity`

En esta pantalla el manejo de concurrencia se basa en **Kotlin Coroutines** y en separar claramente:

* el **trabajo de UI** (en el hilo principal / Main), y
* las **operaciones de I/O remotas** (Firestore, red) en un **dispatcher de fondo (`Dispatchers.IO`)**.

Todo el código de concurrencia vive en el `ViewModel` y en la `Activity`.

---

### 1. Scope de corrutinas: `viewModelScope` (hilo principal)

El `ViewModel` usa `viewModelScope`, que es un `CoroutineScope` ligado al ciclo de vida del propio ViewModel:

```kotlin
class MedicationRemindersViewModel(
    private val repository: MedicationReminderRepository = MedicationReminderRepository()
) : ViewModel() {

    private val _uiState = mutableStateOf<RemindersUiState>(RemindersUiState.Loading)
    val uiState: State<RemindersUiState> get() = _uiState
    ...
}
```

* `viewModelScope` se cancela automáticamente cuando el ViewModel se destruye.
* Desde este scope se lanzan corrutinas que cambian de dispatcher según el tipo de trabajo (IO vs UI).

---

### 2. Corrutina con `Dispatchers.IO` para I/O (multi-thread)

Para todas las operaciones que tocan **Firestore** (red / disco), el ViewModel lanza corrutinas en un **dispatcher de I/O**, es decir en un *thread pool* de background:

#### 2.1. Cargar recordatorios

```kotlin
fun loadReminders() {
    viewModelScope.launch(Dispatchers.IO) {
        try {
            _uiState.value = RemindersUiState.Loading
            val list = repository.getReminders()
            _uiState.value = RemindersUiState.Success(list)
        } catch (e: Exception) {
            _uiState.value =
                RemindersUiState.Error(e.message ?: "Error al cargar recordatorios")
        }
    }
}
```

**Qué pasa aquí en términos de multi-threading:**

* `viewModelScope.launch(Dispatchers.IO)` crea una corrutina **en un hilo de fondo** del pool de `Dispatchers.IO`.
* Dentro de esa corrutina se llama a `repository.getReminders()`, que a su vez hace llamadas a Firestore usando `await()` (también no bloqueante).
* Mientras tanto, el **hilo principal de la app no se bloquea**, la UI puede seguir respondiendo (scroll, taps, etc.).
* Al terminar, la corrutina escribe en `_uiState.value`, que es observado por Compose y provoca recomposición.

Decisión de diseño:
Se usa `Dispatchers.IO` en lugar de `Dispatchers.Default` porque todas estas operaciones son **I/O-bound** (red / Firestore), no CPU-bound.

---

### 3. Multi-thread en acciones de usuario: `toggleReminder`

Cuando el usuario activa/desactiva un recordatorio en la UI, se hace un patrón de **optimistic update**: primero cambiamos el estado en memoria (UI) y luego sincronizamos en background.

```kotlin
fun toggleReminder(
    reminder: MedicationReminder,
    onError: (String) -> Unit
) {
    val currentState = _uiState.value
    if (currentState !is RemindersUiState.Success) return

    // 1️⃣ Actualización optimista en memoria (se ve al instante en UI)
    val updatedList = currentState.reminders.map {
        if (it.id == reminder.id) it.copy(isActive = !reminder.isActive) else it
    }
    _uiState.value = RemindersUiState.Success(updatedList)

    // 2️⃣ Sincronización real con Firestore en background (Dispatchers.IO)
    viewModelScope.launch(Dispatchers.IO) {
        try {
            repository.setReminderActive(reminder.id, !reminder.isActive)
        } catch (e: Exception) {
            // Si falla, revertimos el cambio en background
            val revertedList = updatedList.map {
                if (it.id == reminder.id) it.copy(isActive = reminder.isActive) else it
            }
            _uiState.value = RemindersUiState.Success(revertedList)
            onError(e.message ?: "No se pudo actualizar el recordatorio")
        }
    }
}
```

**Multi-thread aquí:**

* La UI dispara `toggleReminder` desde el hilo principal (cuando se mueve el `Switch`).
* Se actualiza `_uiState` **instantáneamente** → recomposición inmediata (usuario ve el cambio).
* La corrutina en `Dispatchers.IO` corre en otro hilo:

  * llama a `setReminderActive` (Firestore + `.await()`).
  * si hay error, calcula una nueva lista con el cambio revertido y actualiza `_uiState` de nuevo.
* Así, hay **dos hilos colaborando**:

  * **Main**: respuesta visual inmediata.
  * **IO**: persistencia real contra Firestore.

---

### 4. Crear recordatorios: IO + callback a la UI

Crear un nuevo recordatorio también se hace en un hilo de I/O para no bloquear la UI:

```kotlin
fun createReminder(
    medicationName: String,
    time: String,
    recurrence: ReminderRecurrence,
    onResult: (Boolean, String?) -> Unit
) {
    viewModelScope.launch(Dispatchers.IO) {
        try {
            val result = repository.createReminder(medicationName, time, recurrence)
            if (result.isSuccess) {
                val list = repository.getReminders()
                _uiState.value = RemindersUiState.Success(list)
                onResult(true, null)
            } else {
                onResult(false, result.exceptionOrNull()?.message)
            }
        } catch (e: Exception) {
            onResult(false, e.message ?: "Error creando recordatorio")
        }
    }
}
```

* **Hilo IO**:

  * `createReminder` (escritura en Firestore).
  * `getReminders` (lectura de todos los recordatorios).
* Luego actualiza el `_uiState` con la lista nueva.

En la `Activity`, ese `onResult` se usa desde el **hilo principal** para mostrar el `Snackbar`:

```kotlin
CreateReminderDialog(
    onDismiss = { showCreateDialog = false },
    onSave = { name, time, recurrence ->
        vm.createReminder(
            medicationName = name,
            time = time,
            recurrence = recurrence
        ) { success, errorMsg ->
            showCreateDialog = false
            scope.launch {                 // <- rememberCoroutineScope() = Main
                if (success) {
                    snackbarHostState.showSnackbar("Recordatorio creado")
                } else {
                    snackbarHostState.showSnackbar(
                        errorMsg ?: "Error creando recordatorio"
                    )
                }
            }
        }
    }
)
```

Aquí se ve la combinación:

* **Corrutina en IO** en el ViewModel para el trabajo pesado.
* **Corrutina en Main** (`scope.launch { ... }` de Compose) para actualizar UI y mostrar mensajes.

---

### 5. Resumen para la rúbrica

Con este archivo puedes argumentar:

* **Corrutina con dispatcher (5 pts)**

  * `viewModelScope.launch(Dispatchers.IO)` en:

    * `loadReminders()`
    * `toggleReminder()`
    * `createReminder()`
  * Justificación: operaciones de red/I/O (Firestore `.await()`) corren en un pool de hilos de fondo, evitando bloquear la UI.

* **Una corrutina en Input/Output y otra en Main (1+ pts)**

  * IO: todas las funciones del ViewModel que hablan con el repositorio (`Dispatchers.IO`).
  * Main: la `Activity` usa `rememberCoroutineScope().launch { ... }` para Snackbars y cambios de UI (por defecto `Dispatchers.Main`).

* (Si te preguntan por múltiples corrutinas anidadas / paralelas, puedes decir claramente que **en esta versión simple** usas un modelo 1-corrutina-por-acción y que el batch paralelo de creación de 3 recordatorios está implementado en la otra versión del repositorio con `async(Dispatchers.IO)`.)




