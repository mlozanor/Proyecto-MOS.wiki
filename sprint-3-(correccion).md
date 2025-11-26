

## 1. Librerías de caché de imágenes

**(Glide / Picasso / NetworkCachedImage / Kingfisher / Coil)**

Para el manejo de imágenes remotas en la app (fotos de medicamentos, logos de farmacia, banners, etc.) usamos librerías especializadas que ya traen incorporada una estrategia de **caché en memoria + disco** con políticas LRU y reutilización de bitmaps. Esto reduce consumo de datos, tiempos de carga y picos de memoria.

### 1.1 Glide (Android)

Glide es una librería de carga de imágenes muy optimizada para Android que mantiene:

* **Caché en memoria (LRU)** para bitmaps decodificados.
* **Caché en disco** para los archivos originales o transformados.
* Estrategias de redimensionamiento / downsampling para evitar bitmaps gigantes en memoria.

Uso típico en una `ImageView`:

```kotlin
Glide.with(context)
    .load(imageUrl)
    .placeholder(R.drawable.placeholder_pill)
    .error(R.drawable.ic_error)
    .centerCrop()
    .into(medicationImageView)
```

Decisión de implementación: cuando la pantalla es basada en Views tradicionales (no Compose), Glide nos da un flujo muy fluido para la mayoría de casos y se integra bien con el ciclo de vida de `Activity`/`Fragment`. Su caché LRU evita cargar repetidamente la misma imagen desde la red.

---

### 1.2 Picasso (Android – legado / fallback)

Picasso es otra librería de carga de imágenes con un API muy simple. También mantiene:

* Caché en memoria basada en LRU.
* Caché en disco configurada mediante `OkHttp`.

Ejemplo clásico:

```kotlin
Picasso.get()
    .load(imageUrl)
    .fit()
    .centerCrop()
    .into(medicationImageView)
```

Decisión de implementación: se usa principalmente como **referencia histórica/legado** o en módulos más simples donde se prioriza la simplicidad del API. Comparada con Glide/Coil, Picasso tiene menos optimizaciones modernas, por eso para pantallas nuevas preferimos Coil o Glide.

---

### 1.3 NetworkCachedImage / NetworkCacheImage (wrapper propio)

En la capa de UI podemos envolver la librería de imágenes en un componente propio, por ejemplo un `@Composable` llamado `NetworkCachedImage`, que oculta la librería interna (Coil / Glide) y centraliza la configuración de caché, placeholders y errores.

Ejemplo simplificado con Coil por debajo:

```kotlin
@Composable
fun NetworkCachedImage(
    url: String,
    contentDescription: String?,
    modifier: Modifier = Modifier
) {
    AsyncImage(
        model = ImageRequest.Builder(LocalContext.current)
            .data(url)
            .crossfade(true)
            .build(),
        contentDescription = contentDescription,
        modifier = modifier,
        contentScale = ContentScale.Crop
    )
}
```

Decisión de implementación:

* Nos permite **cambiar Coil por otra librería** sin tocar todas las pantallas.
* Establecemos un comportamiento consistente de caché y de placeholders para toda la app.
* Seguimos aprovechando la caché LRU de la librería que usemos internamente.

---

### 1.4 Kingfisher (iOS)

En iOS usamos Kingfisher para carga y caché de imágenes remotas. Kingfisher:

* Usa internamente **NSCache** para caché en memoria con política LRU.
* Mantiene también caché en disco configurable (tamaño máximo, expiración, etc.).

Ejemplo típico en SwiftUI:

```swift
import Kingfisher

struct MedicationImageView: View {
    let url: URL

    var body: some View {
        KFImage(url)
            .placeholder {
                ProgressView()
            }
            .resizable()
            .scaledToFill()
            .clipped()
    }
}
```

Decisión de implementación:

* API muy natural en SwiftUI.
* Manejo automático de **descarga, decodificación, caché, invalidación y limpieza**, lo que simplifica el código de las vistas y reduce el riesgo de leaks o de imágenes “zombies”.

---

### 1.5 Coil (Android + Jetpack Compose)

En pantallas modernas basadas en Compose, la librería principal de imágenes es **Coil**, pensada específicamente para Kotlin y Coroutines.

Características principales:

* Caché en memoria y disco con política LRU.
* Integración directa con Coroutines y Compose (`AsyncImage`).
* Soporte de cancelación automática cuando el `Composable` sale de pantalla.

Ejemplo de uso:

```kotlin
@Composable
fun MedicationImage(url: String) {
    AsyncImage(
        model = ImageRequest.Builder(LocalContext.current)
            .data(url)
            .crossfade(true)
            .build(),
        contentDescription = "Foto medicamento",
        modifier = Modifier
            .size(72.dp)
            .clip(RoundedCornerShape(12.dp)),
        contentScale = ContentScale.Crop
    )
}
```

Decisión de implementación:

* Para Compose, Coil es más idiomático que Glide/Picasso y se integra mejor con las recomposiciones.
* La caché LRU ya viene configurada, y la librería se encarga de reutilizar y reciclar bitmaps según la memoria disponible.

---

## 2. Estructuras de caché / colecciones optimizadas

**(LRU / SparseArray / ArrayMap / NSCache)**

Además de usar librerías de imágenes, la app implementa estructuras propias de caché para otros datos (ej. analíticas, lookups, etc.). En particular se hace uso de:

* Un **LRU Cache** para analíticas (`AnalyticsLruCache`), basada en `LinkedHashMap`.
* Estructuras optimizadas como `SparseArray` y `ArrayMap` en Android.
* `NSCache` en iOS, especialmente para objetos pesados.

---

### 2.1 LRU Cache de Analíticas (`AnalyticsLruCache`)

En el código que compartiste, la clase `AnalyticsLruCache` implementa un caché LRU persistente para objetos `UserAnalytics`.

#### Estructura interna

```kotlin
class AnalyticsLruCache(
    private val context: Context,
    private val maxSize: Int = MAX_CACHE_SIZE
) {

    private val cache = object : LinkedHashMap<String, UserAnalytics>(maxSize, 0.75f, true) {
        override fun removeEldestEntry(eldest: MutableMap.MutableEntry<String, UserAnalytics>?): Boolean {
            return size > maxSize
        }
    }

    private val gson = Gson()
    private val CACHE_KEY = stringPreferencesKey("analytics_cache_data")

    companion object {
        private const val MAX_CACHE_SIZE = 10
    }

    // ...
}
```

**Decisiones clave:**

* Se usa un `LinkedHashMap<K, V>` con el parámetro `accessOrder = true` (el tercer parámetro del constructor), lo que hace que la estructura mantenga los elementos ordenados por **último acceso** y no por orden de inserción.
* Se sobreescribe `removeEldestEntry` para que cuando `size > maxSize` se elimine automáticamente el elemento menos recientemente usado (**LRU**).
* `maxSize` se fija en **10 entradas** (`MAX_CACHE_SIZE = 10`), equilibrando:

  * Mantener suficientes combinaciones de filtros en caché (periodo + modo de entrega).
  * No crecer demasiado en memoria.

#### Operaciones principales

```kotlin
@Synchronized
fun get(key: String): UserAnalytics? {
    return cache[key]
}

@Synchronized
fun put(key: String, value: UserAnalytics) {
    cache[key] = value
}
```

* `@Synchronized` se usa para evitar condiciones de carrera cuando el caché es accedido desde múltiples coroutines/hilos.
* Cada acceso actualiza el orden LRU gracias a `accessOrder = true`.

#### Persistencia en DataStore

```kotlin
suspend fun saveToDisk() {
    val cacheMap = synchronized(cache) {
        cache.toMap()
    }
    val json = gson.toJson(cacheMap)
    context.dataStore.edit { preferences ->
        preferences[CACHE_KEY] = json
    }
}

suspend fun loadFromDisk() {
    val json = context.dataStore.data.map { it[CACHE_KEY] }.first()
    if (!json.isNullOrEmpty()) {
        val type = object : TypeToken<Map<String, UserAnalytics>>() {}.type
        val savedCache: Map<String, UserAnalytics> = gson.fromJson(json, type)
        synchronized(cache) {
            cache.clear()
            cache.putAll(savedCache)
        }
    }
}
```

* El caché completo se serializa a JSON con Gson y se guarda en **DataStore** bajo la clave `analytics_cache_data`.
* Al iniciar la pantalla, `loadFromDisk()` reconstruye el mapa en memoria, recuperando las últimas analíticas consultadas para uso offline.

#### Uso desde la UI (clave de caché)

En `AnalyticsScreen` se construye una clave que representa los filtros actuales:

```kotlin
val days = when (selectedPeriod) {
    "Últimos 7 días" -> 7
    "Últimos 30 días" -> 30
    "Últimos 90 días" -> 90
    else -> null
}
val mode = when {
    showDelivery && showPickup -> null
    showDelivery && !showPickup -> DeliveryMode.DELIVERY
    !showDelivery && showPickup -> DeliveryMode.PICKUP
    else -> null
}
val cacheKey = "analytics_${days ?: "all"}_${mode?.name ?: "all"}"
```

Esta clave (`analytics_30_all`, `analytics_7_DELIVERY`, etc.) se usa para:

```kotlin
analyticsCache.put(cacheKey, analytics)
analyticsCache.saveToDisk()
```

Decisión de diseño: la clave combina periodo + modo de entrega, de modo que el LRU sea **por combinación de filtros** y no solo por usuario.

---

### 2.2 `SparseArray` (Android)

`SparseArray<T>` es una estructura optimizada para mapear enteros (`Int`) a objetos, ocupando menos memoria que un `HashMap<Int, T>`.

Uso típico (ejemplo simplificado para mapear días del mes a un objeto de configuración):

```kotlin
private val dayConfig = SparseArray<DayConfig>()

fun initDayConfig() {
    // Día 1: color especial
    dayConfig.put(1, DayConfig(highlightColor = Color(0xFFE74C3C)))
    // Día 15: otro estilo
    dayConfig.put(15, DayConfig(highlightColor = Color(0xFF3498DB)))
}

fun getConfigForDay(day: Int): DayConfig? = dayConfig.get(day)
```

Decisiones de implementación:

* Se prefiere `SparseArray` cuando la clave es un `Int` (por ejemplo IDs de recursos, días, estados numéricos) y el mapa no es gigantesco.
* Reduce **overhead de boxing/unboxing** (evita convertir `Int` a `Integer` como en `HashMap<Int, T>`).
* Ideal para lookups frecuentes en UI (por ejemplo en gráficos como `RefillBarChart`).

---

### 2.3 `ArrayMap` (Android)

`ArrayMap<K, V>` es una alternativa más ligera a `HashMap<K, V>` para mapas pequeños/medianos. Está optimizada para reducir memoria a costa de operaciones un poco más costosas en O(n) para algunas operaciones.

Ejemplo de uso (mapear `String` → `Color` para estados de pedido):

```kotlin
private val statusColors = ArrayMap<String, Color>().apply {
    put("ACTIVE", Color(0xFF3498DB))
    put("COMPLETED", Color(0xFF2ECC71))
    put("CANCELLED", Color(0xFFE74C3C))
}

fun getStatusColor(status: String): Color {
    return statusColors[status] ?: Color.Gray
}
```

Decisiones de implementación:

* `ArrayMap` es útil cuando el tamaño del mapa es relativamente pequeño (p.ej. 3–20 entradas) y se consulta muchas veces.
* Almacena las claves y valores en arreglos contiguos, lo que reduce overhead de objetos y mejora **localidad de referencia**.
* Es apropiado para **constantes de UI** (colores, etiquetas, íconos) donde no vale la pena el coste en memoria de un `HashMap` completo.

---

### 2.4 `NSCache` (iOS)

`NSCache` es la estructura estándar de caché en iOS. A diferencia de un diccionario normal:

* Elimina entradas automáticamente bajo presión de memoria (no hace falta invalidar todo manualmente).
* Permite establecer límites de **count** y **totalCostLimit** (por ejemplo tamaño de imágenes en bytes).
* Es thread-safe para usos típicos.

Ejemplo de caché de imágenes manual (además de lo que ya hace Kingfisher):

```swift
let imageCache = NSCache<NSString, UIImage>()
imageCache.countLimit = 100 // máximo 100 imágenes

func cachedImage(for url: NSString) -> UIImage? {
    return imageCache.object(forKey: url)
}

func storeImage(_ image: UIImage, for url: NSString) {
    imageCache.setObject(image, forKey: url)
}
```

Decisiones de implementación:

* Se usa para objetos relativamente pesados (`UIImage`, modelos parseados, etc.).
* El sistema puede limpiar la caché cuando hay presión de memoria, reduciendo el riesgo de cierres inesperados.
* Es análogo conceptual a `LruCache`/`LinkedHashMap` + política LRU en Android, pero gestionado por Apple.

