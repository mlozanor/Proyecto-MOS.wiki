¡Listo! Aquí tienes tu wiki completa, sin emojis, con las preguntas de negocio unificadas, con el cambio de “View Medications” → “Analytics View”, y con el “Orders View” protegido para bloquear edición/borrado sin conexión. Incluye todos los fragmentos de código listos para copiar.

---

# ESTRUCTURA DE LA PRESENTACIÓN (4 MINUTOS INICIALES)

### Minuto 1: Multi-threading (Implementación correcta)

**Qué decir:**

```
Implementé estrategias de multi-threading con Kotlin Coroutines en tres contextos:

1. UploadPrescriptionPDFActivity - Subida de PDFs con Dispatchers.IO y Main
2. UploadPrescriptionPhotoActivity - Procesamiento de imágenes con corrutinas anidadas

Utilizamos viewModelScope y lifecycleScope con structured concurrency 
para manejo automático del ciclo de vida y prevención de memory leaks.
```

**Código clave (IO + Main): `UploadPrescriptionPDFActivity.kt`**

```kotlin
class UploadPrescriptionPDFActivity : AppCompatActivity() {

    private fun uploadPdfToFirebase(pdfUri: Uri) {
        lifecycleScope.launch(Dispatchers.IO) {
            try {
                val pdfBytes = contentResolver.openInputStream(pdfUri)?.use { it.readBytes() }
                    ?: throw IllegalArgumentException("Archivo PDF inválido")

                val storageRef = FirebaseStorage.getInstance()
                    .reference
                    .child("prescriptions/${UUID.randomUUID()}.pdf")

                storageRef.putBytes(pdfBytes).await()
                val downloadUrl = storageRef.downloadUrl.await()

                withContext(Dispatchers.Main) {
                    showSuccessMessage(downloadUrl.toString())
                    updateUploadProgress(100)
                    navigateToConfirmation()
                }
            } catch (e: Exception) {
                withContext(Dispatchers.Main) {
                    showErrorMessage(e.message ?: "Error subiendo PDF")
                }
            }
        }
    }

    private fun showSuccessMessage(url: String) { /* UI */ }
    private fun updateUploadProgress(pct: Int) { /* UI */ }
    private fun navigateToConfirmation() { /* UI */ }
    private fun showErrorMessage(msg: String) { /* UI */ }
}
```

**Código clave (corrutinas anidadas): `UploadPrescriptionPhotoActivity.kt`**

```kotlin
class UploadPrescriptionPhotoActivity : AppCompatActivity() {

    private fun processAndUploadPhotos(photoUris: List<Uri>) {
        lifecycleScope.launch(Dispatchers.IO) {
            try {
                val processed = photoUris.map { uri ->
                    async {
                        val bitmap = contentResolver.openInputStream(uri)?.use { input ->
                            BitmapFactory.decodeStream(input)
                        } ?: throw IllegalArgumentException("Imagen inválida")

                        val scaled = Bitmap.createScaledBitmap(
                            bitmap, bitmap.width / 2, bitmap.height / 2, true
                        )

                        val bytes = ByteArrayOutputStream().use { out ->
                            scaled.compress(Bitmap.CompressFormat.JPEG, 80, out)
                            out.toByteArray()
                        }

                        val storageRef = FirebaseStorage.getInstance()
                            .reference
                            .child("prescriptions/photos/${UUID.randomUUID()}.jpg")

                        storageRef.putBytes(bytes).await()
                        storageRef.downloadUrl.await().toString()
                    }
                }

                val urls = processed.awaitAll()
                savePhotosMetadata(urls)

                withContext(Dispatchers.Main) {
                    showSuccessMessage("${urls.size} fotos subidas")
                    navigateToConfirmation()
                }
            } catch (e: Exception) {
                withContext(Dispatchers.Main) { showErrorMessage(e.message ?: "Error procesando fotos") }
            }
        }
    }

    private suspend fun savePhotosMetadata(urls: List<String>) { /* Firestore o Room */ }
    private fun showSuccessMessage(msg: String) { /* UI */ }
    private fun navigateToConfirmation() { /* UI */ }
    private fun showErrorMessage(msg: String) { /* UI */ }
}
```

**Código clave (background sync): `NfcSyncWorker.kt`**

```kotlin
class NfcSyncWorker(
    appContext: Context,
    workerParams: WorkerParameters
) : CoroutineWorker(appContext, workerParams) {

    override suspend fun doWork(): Result {
        val db = AppDatabase.getDatabase(applicationContext)
        val dao = db.nfcPrescriptionDao()
        val pending = dao.getAll()

        if (pending.isEmpty()) return Result.success()

        var allOk = true
        for (p in pending) {
            try {
                val nfcData = Gson().fromJson(p.nfcDataJson, NfcData::class.java)
                uploadPrescriptionToFirebase(nfcData)
                dao.delete(p)
            } catch (e: Exception) {
                allOk = false
                Log.e("NfcSyncWorker", "Error syncing: ${e.message}")
            }
        }
        return if (allOk) Result.success() else Result.retry()
    }

    private suspend fun uploadPrescriptionToFirebase(nfcData: NfcData) {
        // Implementación de subida (Firestore/Storage)
    }
}
```

---

### Minuto 2: Local Storage (Implementación)

**Qué decir:**

```
Implementé los 4 tipos de almacenamiento local (25 puntos):

1. Room Database (10pts) - OrderEntity, OrderItemEntity, NfcPrescriptionEntity,
   MedicationEntity, GlobalMedication con relaciones One-to-Many
2. DataStore Preferences (5pts) - UserPreferencesManager para delivery preferences,
   RememberSessionPrefs para mantener sesión activa
3. Archivos Locales (5pts) - LocalFileManager generando recibos en JSON
4. SharedPreferences (5pts) - SharedPrefsManager para flags, contadores y configuración UI
```

**Room: entidades y base:**
`OrderEntity.kt`

```kotlin
@Entity(tableName = "orders")
data class OrderEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val userId: String,
    val totalAmount: Double,
    val status: String,
    val createdAt: Long,
    val syncedToFirebase: Boolean = false,
    val firebaseOrderId: String? = null
)
```

`OrderItemEntity.kt`

```kotlin
@Entity(
    tableName = "order_items",
    foreignKeys = [
        ForeignKey(
            entity = OrderEntity::class,
            parentColumns = ["id"],
            childColumns = ["orderId"],
            onDelete = ForeignKey.CASCADE
        )
    ],
    indices = [Index("orderId"), Index("medicationId")]
)
data class OrderItemEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val orderId: Long,
    val medicationId: String,
    val medicationName: String,
    val quantity: Int,
    val price: Double
)
```

`NfcPrescriptionEntity.kt`

```kotlin
@Entity(tableName = "nfc_prescriptions")
data class NfcPrescriptionEntity(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val userId: String,
    val nfcDataJson: String,
    val createdAt: Long
)
```

`MedicationEntity.kt`

```kotlin
@Entity(tableName = "medications")
data class MedicationEntity(
    @PrimaryKey val id: String,
    val name: String
)
```

`GlobalMedication.kt`

```kotlin
@Entity(tableName = "global_medications")
data class GlobalMedication(
    @PrimaryKey val id: String,
    val name: String,
    val lastAccessedAt: Long = System.currentTimeMillis()
)
```

`AppDatabase.kt`

```kotlin
@Database(
    entities = [
        OrderEntity::class,
        OrderItemEntity::class,
        NfcPrescriptionEntity::class,
        MedicationEntity::class,
        GlobalMedication::class
    ],
    version = 1
)
abstract class AppDatabase : RoomDatabase() {

    abstract fun orderDao(): OrderDao
    abstract fun orderItemDao(): OrderItemDao
    abstract fun nfcPrescriptionDao(): NfcPrescriptionDao
    abstract fun globalMedicationDao(): GlobalMedicationDao

    companion object {
        @Volatile private var INSTANCE: AppDatabase? = null

        fun getDatabase(context: Context): AppDatabase {
            return INSTANCE ?: synchronized(this) {
                Room.databaseBuilder(
                    context.applicationContext,
                    AppDatabase::class.java,
                    "mymeds_database"
                ).build().also { INSTANCE = it }
            }
        }
    }
}
```

**DataStore:** `UserPreferencesManager.kt`

```kotlin
class UserPreferencesManager(context: Context) {

    private val Context.dataStore by preferencesDataStore("user_preferences")
    private val dataStore = context.dataStore

    companion object {
        val DELIVERY_ADDRESS = stringPreferencesKey("delivery_address")
        val DELIVERY_INSTRUCTIONS = stringPreferencesKey("delivery_instructions")
        val NOTIFICATION_ENABLED = booleanPreferencesKey("notification_enabled")
    }

    val userPreferences: Flow<UserPreferences> = dataStore.data.map { p ->
        UserPreferences(
            deliveryAddress = p[DELIVERY_ADDRESS] ?: "",
            deliveryInstructions = p[DELIVERY_INSTRUCTIONS] ?: "",
            notificationEnabled = p[NOTIFICATION_ENABLED] ?: true
        )
    }

    suspend fun updateDeliveryAddress(address: String) {
        dataStore.edit { it[DELIVERY_ADDRESS] = address }
    }
}

data class UserPreferences(
    val deliveryAddress: String,
    val deliveryInstructions: String,
    val notificationEnabled: Boolean
)
```

**Archivos locales:** `LocalFileManager.kt`

```kotlin
class LocalFileManager(private val context: Context) {

    private val receiptsDir = File(context.filesDir, "receipts").apply { mkdirs() }
    private val prescriptionsDir = File(context.filesDir, "prescriptions").apply { mkdirs() }

    suspend fun saveReceipt(order: OrderEntity, items: List<OrderItemEntity>): File =
        withContext(Dispatchers.IO) {
            val receipt = Receipt(
                orderId = order.id,
                date = order.createdAt,
                items = items.map { ReceiptItem(it.medicationName, it.quantity, it.price) },
                total = order.totalAmount
            )
            val json = Gson().toJson(receipt)
            val file = File(receiptsDir, "receipt_${order.id}_${System.currentTimeMillis()}.json")
            file.writeText(json)
            file
        }

    suspend fun savePrescriptionTemp(nameHint: String, bytes: ByteArray): File =
        withContext(Dispatchers.IO) {
            val file = File(prescriptionsDir, "${nameHint}_${System.currentTimeMillis()}.bin")
            file.writeBytes(bytes)
            file
        }
}

data class Receipt(
    val orderId: Long,
    val date: Long,
    val items: List<ReceiptItem>,
    val total: Double
)
data class ReceiptItem(val name: String, val qty: Int, val price: Double)
```

**SharedPreferences:** `SharedPrefsManager.kt`

```kotlin
class SharedPrefsManager(context: Context) {
    private val prefs = context.getSharedPreferences("mymeds_prefs", Context.MODE_PRIVATE)

    fun setFirstLaunch(isFirst: Boolean) = prefs.edit().putBoolean("first_launch", isFirst).apply()
    fun isFirstLaunch(): Boolean = prefs.getBoolean("first_launch", true)

    fun incrementOrderCount() {
        val current = prefs.getInt("order_count", 0)
        prefs.edit().putInt("order_count", current + 1).apply()
    }
    fun getOrderCount(): Int = prefs.getInt("order_count", 0)

    fun setThemeMode(isDark: Boolean) = prefs.edit().putBoolean("dark_theme", isDark).apply()
    fun isDarkTheme(): Boolean = prefs.getBoolean("dark_theme", false)
}
```

---

### Minuto 3: Eventual Connectivity (Implementación)

**Qué decir:**

```
Implementé estrategia offline-first con 5 escenarios:

1. Upload PDF/Photo Prescriptions - Guardar local primero, sincronizar después
2. Create Orders - Room database first, sync con flag tracking
3. Analytics View - Cache-aside con refresh automático
4. Session Management - DataStore con auto-login de 7 días
5. Orders View protegida - No permite editar ni borrar sin conexión

Todos con visual feedback claro y cola de acciones pendientes.
```

**Checker de conectividad + callback:** `Connectivity.kt`

```kotlin
class ConnectivityChecker(private val context: Context) {
    fun isConnected(): Boolean {
        val cm = context.getSystemService(ConnectivityManager::class.java)
        val network = cm.activeNetwork ?: return false
        val caps = cm.getNetworkCapabilities(network) ?: return false
        return caps.hasCapability(NetworkCapabilities.NET_CAPABILITY_INTERNET)
    }

    fun registerDefault(onAvailable: () -> Unit, onLost: () -> Unit): ConnectivityManager.NetworkCallback {
        val cm = context.getSystemService(ConnectivityManager::class.java)
        val cb = object : ConnectivityManager.NetworkCallback() {
            override fun onAvailable(network: Network) { onAvailable() }
            override fun onLost(network: Network) { onLost() }
        }
        cm.registerDefaultNetworkCallback(cb)
        return cb
    }

    fun unregister(cb: ConnectivityManager.NetworkCallback) {
        val cm = context.getSystemService(ConnectivityManager::class.java)
        cm.unregisterNetworkCallback(cb)
    }
}
```

**Trigger de sync con WorkManager al reconectar:**

```kotlin
fun enqueuePrescriptionSync(context: Context) {
    val work = OneTimeWorkRequestBuilder<PrescriptionSyncWorker>()
        .setConstraints(Constraints.Builder().setRequiredNetworkType(NetworkType.CONNECTED).build())
        .build()
    WorkManager.getInstance(context).enqueueUniqueWork(
        "sync_prescriptions", ExistingWorkPolicy.REPLACE, work
    )
}
```

**Upload con modo offline primero:** `UploadPrescriptionPDFActivity.kt` (fragmento)

```kotlin
private fun handlePdfUpload(uri: Uri) {
    if (!ConnectivityChecker(this).isConnected()) {
        lifecycleScope.launch(Dispatchers.IO) {
            val bytes = contentResolver.openInputStream(uri)?.use { it.readBytes() } ?: return@launch
            val local = LocalFileManager(this@UploadPrescriptionPDFActivity)
                .savePrescriptionTemp("rx_pdf", bytes)

            val db = AppDatabase.getDatabase(this@UploadPrescriptionPDFActivity)
            db.prescriptionDao().insert(
                PrescriptionQueueEntity(
                    userId = getCurrentUserId(),
                    localPath = local.absolutePath,
                    type = "PDF",
                    createdAt = System.currentTimeMillis(),
                    syncStatus = false
                )
            )
            withContext(Dispatchers.Main) { showToast("Guardado localmente. Se subirá cuando haya conexión.") }
        }
    } else {
        uploadPdfToFirebase(uri)
    }
}
```

**Worker de prescripciones diferidas:** `PrescriptionSyncWorker.kt`

```kotlin
class PrescriptionSyncWorker(
    context: Context,
    params: WorkerParameters
) : CoroutineWorker(context, params) {

    override suspend fun doWork(): Result {
        val db = AppDatabase.getDatabase(applicationContext)
        val dao = db.prescriptionDao()
        val pending = dao.getPendingSync() // WHERE syncStatus = 0

        if (pending.isEmpty()) return Result.success()

        var ok = true
        for (q in pending) {
            try {
                val file = File(q.localPath)
                val ref = FirebaseStorage.getInstance()
                    .reference
                    .child("prescriptions/${q.userId}/${file.name}")

                ref.putFile(Uri.fromFile(file)).await()
                val url = ref.downloadUrl.await().toString()

                FirebaseFirestore.getInstance().collection("prescriptions")
                    .add(mapOf("userId" to q.userId, "url" to url, "type" to q.type, "uploadedAt" to System.currentTimeMillis()))
                    .await()

                dao.delete(q)
            } catch (e: Exception) {
                ok = false
            }
        }
        return if (ok) Result.success() else Result.retry()
    }
}
```

**Create Order offline-first:** `OrdersViewModel.kt`

```kotlin
class OrdersViewModel(
    private val repo: OrdersRepository,
    private val connectivity: ConnectivityChecker
) : ViewModel() {

    private val _ui = MutableStateFlow(OrdersUiState())
    val ui: StateFlow<OrdersUiState> = _ui

    fun createOrder(order: OrderEntity, items: List<OrderItemEntity>) {
        viewModelScope.launch {
            val localId = repo.insertLocal(order, items)
            _ui.update { it.copy(message = "Orden creada localmente", orderCreated = true) }

            if (connectivity.isConnected()) {
                try {
                    val remoteId = repo.uploadRemote(order.copy(id = localId), items)
                    repo.markSynced(localId, remoteId)
                    _ui.update { it.copy(message = "Orden sincronizada") }
                } catch (_: Exception) { /* queda en pendiente */ }
            }
        }
    }
}

data class OrdersUiState(val orderCreated: Boolean = false, val message: String? = null)
```

**Orders View protegida (bloqueo sin red) — Compose ejemplo:**

```kotlin
@Composable
fun OrderRow(
    order: OrderEntity,
    isOnline: Boolean,
    onEdit: (OrderEntity) -> Unit,
    onDelete: (OrderEntity) -> Unit
) {
    val disabledAlpha = if (isOnline) 1f else 0.4f
    Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) {
        Column { Text("Orden #${order.id}"); Text(order.status) }
        Row {
            IconButton(
                onClick = { if (isOnline) onEdit(order) },
                enabled = isOnline,
                modifier = Modifier.alpha(disabledAlpha)
            ) { Icon(Icons.Default.Edit, contentDescription = null) }

            IconButton(
                onClick = { if (isOnline) onDelete(order) },
                enabled = isOnline,
                modifier = Modifier.alpha(disabledAlpha)
            ) { Icon(Icons.Default.Delete, contentDescription = null) }
        }
    }
}
```

---

### Minuto 4: Caching (Implementación)

**Qué decir:**

```
Implementé 5 estrategias de caching:

1. Cache-Aside - GlobalMedicationRepository (lazy loading)
2. Write-Through - Orders con deferred upload
3. Deferred Upload - PDF/Photo prescriptions con queue local
4. Offline-First - Todas las operaciones Room-first
5. Document Archival - Receipts y PDFs en file system

Sin librerías de imágenes porque la app no lo requiere,
pero el patrón LRU está implementado en GlobalMedicationRepository.
```

**Cache-aside para Analytics View (repositorio):** `AnalyticsRepository.kt`

```kotlin
class AnalyticsRepository(
    private val dao: OrderItemDao,
    private val firestore: FirebaseFirestore,
    private val prefs: SharedPrefsManager
) {
    val analyticsFlow: Flow<UserAnalyticsData> = dao.getUserAnalytics()

    suspend fun refreshAnalytics() = withContext(Dispatchers.IO) {
        try {
            val remotish = firestore.collection("orders_analytics").document("current").get().await()
            // si hay datos remotos, actualiza Room acorde a tu esquema
            prefs.incrementOrderCount() // ejemplo de side-effect
        } catch (_: Exception) {
            // fallback a cache, no acción
        }
    }
}
```

---

## BUSINESS QUESTION (20 PUNTOS)

**Requisitos:**

* [ ] BQ implementada completamente: How many medicines does a user request through the app, and how much money has the user spent in total and on average
* [ ] Conectada a motor de analítica (Firebase/backend)
* [ ] Pipeline automático (sin procesos manuales)
* [ ] Interfaz gráfica en la app
* [ ] Mismo tablero/base de datos

**Consulta unificada en Room:** `OrderItemDao.kt`

```kotlin
data class UserAnalyticsData(
    val totalMedicines: Int,
    val totalSpent: Double,
    val avgSpent: Double
)

@Dao
interface OrderItemDao {

    @Query("""
        SELECT 
            COUNT(DISTINCT medicationId) AS totalMedicines,
            IFNULL(SUM(price * quantity), 0.0) AS totalSpent,
            IFNULL(AVG(price * quantity), 0.0) AS avgSpent
        FROM order_items
    """)
    fun getUserAnalytics(): Flow<UserAnalyticsData>

    @Query("""
        SELECT medicationId, medicationName, COUNT(*) as orderCount
        FROM order_items
        GROUP BY medicationId, medicationName
        ORDER BY orderCount DESC
        LIMIT 10
    """)
    fun getMostOrderedMedications(): Flow<List<MedicationOrderCount>>
}

data class MedicationOrderCount(
    val medicationId: String,
    val medicationName: String,
    val orderCount: Int
)
```

**ViewModel para la BQ:** `UserAnalyticsViewModel.kt`

```kotlin
class UserAnalyticsViewModel(
    private val orderItemDao: OrderItemDao,
    private val repo: AnalyticsRepository
) : ViewModel() {

    val userAnalytics: StateFlow<UserAnalyticsData> =
        orderItemDao.getUserAnalytics()
            .stateIn(viewModelScope, SharingStarted.Lazily, UserAnalyticsData(0, 0.0, 0.0))

    val topMedications: StateFlow<List<MedicationOrderCount>> =
        orderItemDao.getMostOrderedMedications()
            .stateIn(viewModelScope, SharingStarted.Lazily, emptyList())

    fun refresh() {
        viewModelScope.launch { repo.refreshAnalytics() }
    }
}
```

**Compose para KPIs y ranking:** `AnalyticsScreen.kt` (fragmento)

```kotlin
@Composable
fun AnalyticsKpis(data: UserAnalyticsData) {
    Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.spacedBy(12.dp)) {
        Kpi(title = "Medicamentos solicitados", value = data.totalMedicines.toString())
        Kpi(title = "Gasto total", value = data.totalSpent.toCurrency())
        Kpi(title = "Gasto promedio", value = data.avgSpent.toCurrency())
    }
}

@Composable
fun TopMedicationsList(items: List<MedicationOrderCount>) {
    LazyColumn {
        items(items) { m ->
            Row(Modifier.fillMaxWidth().padding(vertical = 8.dp), horizontalArrangement = Arrangement.SpaceBetween) {
                Text(m.medicationName)
                Text("${m.orderCount}")
            }
        }
    }
}

@Composable private fun Kpi(title: String, value: String) {
    Card(Modifier.weight(1f)) { Column(Modifier.padding(12.dp)) { Text(title); Text(value, fontWeight = FontWeight.Bold) } }
}

private fun Double.toCurrency(): String =
    NumberFormat.getCurrencyInstance(Locale("es", "CO")).format(this)
```

**Qué explicar en la demo:**

1. Pipeline: Room → DAO → Flow → StateFlow → UI.
2. Realtime: al insertar una nueva orden, se actualizan los KPIs.
3. Conexión: sincronización opcional a Firebase para agregados cross-device.
4. Visualización: KPIs + lista de top medicamentos.

---

# MULTI-THREADING (20 PUNTOS) – RESUMEN PARA VIVA

* Corrutinas en IO y en Main para separar I/O pesado y UI.
* Corrutinas anidadas con `async/awaitAll` para paralelizar procesamiento de fotos.
* `CoroutineWorker` en WorkManager para sincronización en segundo plano.

---

# LOCAL STORAGE (25 PUNTOS) – RESUMEN PARA VIVA

* Room: 5 entidades con FK y CASCADE.
* DataStore: preferencias y sesión.
* Archivos: recibos JSON y copias temporales.
* SharedPreferences: flags/counters/config UI.

---

# EVENTUAL CONNECTIVITY (20 PUNTOS) – RESUMEN PARA VIVA

* Upload y órdenes con cola local y reintentos automáticos.
* Analytics View con cache-aside y refresh al reconectar.
* Session offline con DataStore.
* Orders View protegida: sin edición/borrado sin internet.

---

# CACHING (20 PUNTOS) – RESUMEN PARA VIVA

* Cache-aside, write-through, deferred upload, offline-first, document archival.
* LRU conceptual con `lastAccessedAt` y políticas de evicción manual.

---

# SCRIPT DE 1 MINUTO (INTRO)

```
Buenos días/tardes. Voy a presentar las estrategias implementadas en MyMeds Kotlin:

MULTI-THREADING: Implementé Kotlin Coroutines en tres niveles:
1) lifecycleScope con Dispatchers.IO y Main en UploadPrescriptionPDFActivity 
2) Corrutinas anidadas con async/awaitAll en UploadPrescriptionPhotoActivity 
3) CoroutineWorker en NfcSyncWorker para background sync

LOCAL STORAGE: 4 tipos por 25 puntos:
Room (5 entidades con FK y CASCADE), DataStore (Flow), Archivos locales (JSON y PDFs), 
y SharedPreferences para flags y configuración.

EVENTUAL CONNECTIVITY: Offline-first con:
Upload y órdenes con cola local, Analytics View con cache-aside, 
sesión offline 7 días, y Orders View protegida sin edición/borrado offline.

CACHING: Cache-aside, write-through, deferred upload, offline-first y document archival.
LRU conceptual con lastAccessedAt y evicción manual.

BUSINESS QUESTION unificada:
"¿Cuántos medicamentos ha solicitado el usuario y cuánto dinero ha gastado en total y en promedio?"
Pipeline Room → DAO → Flow → UI con actualización inmediata.
```

---

## CHECKLIST RÁPIDO PARA LA DEMO

* Proyecto abierto y archivos clave a mano.
* Emulador con modo avión para demo offline.
* Firebase Console lista para mostrar sync.
* Mostrar botones deshabilitados en Orders View sin conexión.
* Refrescar Analytics y evidenciar cache-aside.

---

¿Quieres que lo exporte también en formato Markdown “listo para wiki” con títulos numerados (1., 1.1., 1.2.) y tabla de contenido? Si te sirve, te lo dejo en esa variante.
