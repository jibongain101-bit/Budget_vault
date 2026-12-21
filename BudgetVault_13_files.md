# Budget Vault, remaining 13 files (without the yml)

Create each file with the exact path shown, then paste the code.

## 1. `settings.gradle.kts`

```kotlin
pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories { google(); mavenCentral() }
}
rootProject.name = "BudgetVault"
include(":app")
```

## 2. `build.gradle.kts`

```kotlin
plugins {
    id("com.android.application") version "8.7.3" apply false
    id("org.jetbrains.kotlin.android") version "2.0.21" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.0.21" apply false
    id("com.google.devtools.ksp") version "2.0.21-1.0.28" apply false
}
```

## 3. `gradle.properties`

```properties
org.gradle.jvmargs=-Xmx2g -Dfile.encoding=UTF-8
android.useAndroidX=true
android.nonTransitiveRClass=true
kotlin.code.style=official
```

## 4. `.gitignore`

```
build/
.gradle/
*.iml
local.properties
.idea/
```

## 5. `app/build.gradle.kts`

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
    id("com.google.devtools.ksp")
}
android {
    namespace = "com.budgetvault.app"
    compileSdk = 35
    defaultConfig {
        applicationId = "com.budgetvault.app"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "1.0"
    }
    buildTypes { release { isMinifyEnabled = false } }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
    buildFeatures { compose = true }
}
dependencies {
    implementation(platform("androidx.compose:compose-bom:2024.10.01"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.activity:activity-compose:1.9.3")
    implementation("androidx.appcompat:appcompat:1.7.0")
    implementation("androidx.biometric:biometric:1.1.0")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.8.7")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.7")
    implementation("androidx.room:room-runtime:2.6.1")
    implementation("androidx.room:room-ktx:2.6.1")
    ksp("androidx.room:room-compiler:2.6.1")
}
```

## 6. `app/src/main/AndroidManifest.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.USE_BIOMETRIC" />
    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:localeConfig="@xml/locales_config"
        android:supportsRtl="true"
        android:theme="@style/Theme.BV">
        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:windowSoftInputMode="adjustResize">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <service
            android:name="androidx.appcompat.app.AppLocalesMetadataHolderService"
            android:enabled="false"
            android:exported="false">
            <meta-data android:name="autoStoreLocales" android:value="true" />
        </service>
    </application>
</manifest>
```

## 7. `app/src/main/java/com/budgetvault/app/Main.kt`

```kotlin
package com.budgetvault.app

import android.app.Application
import android.os.Build
import android.os.Bundle
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge
import androidx.activity.viewModels
import androidx.annotation.StringRes
import androidx.appcompat.app.AppCompatActivity
import androidx.appcompat.app.AppCompatDelegate
import androidx.biometric.BiometricManager
import androidx.biometric.BiometricPrompt
import androidx.compose.foundation.background
import androidx.compose.foundation.border
import androidx.compose.foundation.clickable
import androidx.compose.foundation.layout.Arrangement
import androidx.compose.foundation.layout.Box
import androidx.compose.foundation.layout.Column
import androidx.compose.foundation.layout.PaddingValues
import androidx.compose.foundation.layout.Row
import androidx.compose.foundation.layout.Spacer
import androidx.compose.foundation.layout.fillMaxSize
import androidx.compose.foundation.layout.fillMaxWidth
import androidx.compose.foundation.layout.height
import androidx.compose.foundation.layout.padding
import androidx.compose.foundation.layout.size
import androidx.compose.foundation.layout.statusBarsPadding
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.CircleShape
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.text.KeyboardOptions
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.AlertDialog
import androidx.compose.material3.Button
import androidx.compose.material3.ButtonDefaults
import androidx.compose.material3.Card
import androidx.compose.material3.CardDefaults
import androidx.compose.material3.FilterChip
import androidx.compose.material3.FloatingActionButton
import androidx.compose.material3.LinearProgressIndicator
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.NavigationBar
import androidx.compose.material3.NavigationBarItem
import androidx.compose.material3.NavigationBarItemDefaults
import androidx.compose.material3.OutlinedButton
import androidx.compose.material3.OutlinedTextField
import androidx.compose.material3.Scaffold
import androidx.compose.material3.SnackbarHost
import androidx.compose.material3.SnackbarHostState
import androidx.compose.material3.SnackbarResult
import androidx.compose.material3.Switch
import androidx.compose.material3.Text
import androidx.compose.material3.TextButton
import androidx.compose.material3.darkColorScheme
import androidx.compose.runtime.Composable
import androidx.compose.runtime.LaunchedEffect
import androidx.compose.runtime.getValue
import androidx.compose.runtime.mutableIntStateOf
import androidx.compose.runtime.mutableStateOf
import androidx.compose.runtime.remember
import androidx.compose.runtime.rememberCoroutineScope
import androidx.compose.runtime.setValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Brush
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.res.stringResource
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.text.input.KeyboardType
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.compose.ui.window.Dialog
import androidx.core.content.ContextCompat
import androidx.core.os.LocaleListCompat
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.compose.collectAsStateWithLifecycle
import androidx.lifecycle.viewModelScope
import androidx.room.Dao
import androidx.room.Database
import androidx.room.Entity
import androidx.room.Insert
import androidx.room.PrimaryKey
import androidx.room.Query
import androidx.room.Room
import androidx.room.RoomDatabase
import kotlinx.coroutines.delay
import kotlinx.coroutines.flow.Flow
import kotlinx.coroutines.flow.SharingStarted
import kotlinx.coroutines.flow.stateIn
import kotlinx.coroutines.launch
import java.text.NumberFormat
import java.time.LocalDate
import java.time.LocalDateTime
import java.time.YearMonth
import java.time.format.DateTimeFormatter
import java.util.Locale

// ---------- Data ----------
@Entity(tableName = "tx")
data class Tx(
    @PrimaryKey(autoGenerate = true) val id: Long = 0,
    val income: Boolean,
    val amount: Double,
    val cat: String,
    val note: String,
    val day: Long,
    val ts: Long
)

@Dao
interface TxDao {
    @Query("SELECT * FROM tx ORDER BY day DESC, id DESC") fun all(): Flow<List<Tx>>
    @Insert suspend fun add(t: Tx): Long
    @Query("DELETE FROM tx WHERE id = :id") suspend fun del(id: Long)
    @Query("DELETE FROM tx") suspend fun wipe()
}

@Database(entities = [Tx::class], version = 1, exportSchema = false)
abstract class Db : RoomDatabase() {
    abstract fun dao(): TxDao
    companion object {
        @Volatile private var inst: Db? = null
        fun get(app: Application): Db = inst ?: synchronized(this) {
            inst ?: Room.databaseBuilder(app, Db::class.java, "bv.db").build().also { inst = it }
        }
    }
}

enum class Cat(val emoji: String, @StringRes val label: Int, val income: Boolean = false) {
    FOOD("🍜", R.string.c_food), BAZAR("🛒", R.string.c_bazar), RENT("🏠", R.string.c_rent),
    WIFI("📶", R.string.c_wifi), TRANSPORT("🚌", R.string.c_transport), LAUNDRY("👕", R.string.c_laundry),
    HOME_TRIP("🚆", R.string.c_trip), RECHARGE("📱", R.string.c_recharge), STUDY("📚", R.string.c_study),
    HEALTH("💊", R.string.c_health), FUN("🎬", R.string.c_fun), OTHER("✨", R.string.c_other),
    FROM_HOME("🏡", R.string.c_fromhome, true), SALARY("💼", R.string.c_salary, true),
    TUITION("🎓", R.string.c_tuition, true), GIFT("🎁", R.string.c_gift, true)
}

class Vm(app: Application) : AndroidViewModel(app) {
    private val dao = Db.get(app).dao()
    private val sp = app.getSharedPreferences("bv", 0)
    val txs = dao.all().stateIn(viewModelScope, SharingStarted.WhileSubscribed(5000), emptyList())
    var budget by mutableStateOf(sp.getLong("budget", 0L).toDouble()); private set
    var lock by mutableStateOf(sp.getBoolean("lock", false)); private set
    fun setBudget(v: Double) { budget = v; sp.edit().putLong("budget", v.toLong()).apply() }
    fun setLock(b: Boolean) { lock = b; sp.edit().putBoolean("lock", b).apply() }
    fun add(t: Tx) { viewModelScope.launch { dao.add(t) } }
    fun del(t: Tx) { viewModelScope.launch { dao.del(t.id) } }
    fun wipe() { viewModelScope.launch { dao.wipe() } }
}

// ---------- Theme ----------
val Ink = Color(0xFF0C1118)
val Surf = Color(0xFF151D28)
val Surf2 = Color(0xFF1D2735)
val Gold = Color(0xFFE6B64C)
val Mint = Color(0xFF34D399)
val Rose = Color(0xFFFB7185)
val Mute = Color(0xFF8E99A8)
val Cream = Color(0xFFF3EFE6)
val Dk = Color(0xFF1B1405)

@Composable
fun BvTheme(content: @Composable () -> Unit) = MaterialTheme(
    colorScheme = darkColorScheme(
        primary = Gold, onPrimary = Dk, background = Ink, surface = Surf,
        onSurface = Cream, onBackground = Cream, surfaceVariant = Surf2, error = Rose
    ),
    content = content
)

fun money(d: Double): String = "৳" + NumberFormat.getIntegerInstance(Locale("en", "IN")).format(Math.round(d))

// ---------- Activity ----------
class MainActivity : AppCompatActivity() {
    private val vm: Vm by viewModels()
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge()
        setContent { BvTheme { Root(vm, this) } }
    }
}

fun askBio(a: AppCompatActivity, ok: () -> Unit) {
    val auth = if (Build.VERSION.SDK_INT >= 30)
        BiometricManager.Authenticators.BIOMETRIC_WEAK or BiometricManager.Authenticators.DEVICE_CREDENTIAL
    else BiometricManager.Authenticators.BIOMETRIC_WEAK
    if (BiometricManager.from(a).canAuthenticate(auth) != BiometricManager.BIOMETRIC_SUCCESS) { ok(); return }
    val b = BiometricPrompt.PromptInfo.Builder()
        .setTitle(a.getString(R.string.app_name))
        .setAllowedAuthenticators(auth)
    if (Build.VERSION.SDK_INT < 30) b.setNegativeButtonText(a.getString(R.string.cancel))
    BiometricPrompt(a, ContextCompat.getMainExecutor(a), object : BiometricPrompt.AuthenticationCallback() {
        override fun onAuthenticationSucceeded(result: BiometricPrompt.AuthenticationResult) { ok() }
    }).authenticate(b.build())
}

@Composable
fun Root(vm: Vm, act: AppCompatActivity) {
    var unlocked by remember { mutableStateOf(!vm.lock) }
    LaunchedEffect(Unit) { if (vm.lock) askBio(act) { unlocked = true } }
    if (unlocked) AppScreen(vm) else Box(Modifier.fillMaxSize().background(Ink), contentAlignment = Alignment.Center) {
        Column(horizontalAlignment = Alignment.CenterHorizontally, verticalArrangement = Arrangement.spacedBy(16.dp)) {
            Text("🔒", fontSize = 48.sp)
            Button(onClick = { askBio(act) { unlocked = true } },
                colors = ButtonDefaults.buttonColors(containerColor = Gold, contentColor = Dk)) {
                Text(stringResource(R.string.unlock))
            }
        }
    }
}

@Composable
fun AppScreen(vm: Vm) {
    val txs by vm.txs.collectAsStateWithLifecycle()
    var tab by remember { mutableIntStateOf(0) }
    var adding by remember { mutableStateOf(false) }
    var settings by remember { mutableStateOf(false) }
    val snack = remember { SnackbarHostState() }
    val scope = rememberCoroutineScope()
    val undoLabel = stringResource(R.string.undo)
    val delMsg = stringResource(R.string.deleted)
    val onDelete: (Tx) -> Unit = { t ->
        vm.del(t)
        scope.launch { if (snack.showSnackbar(delMsg, undoLabel) == SnackbarResult.ActionPerformed) vm.add(t) }
    }
    Scaffold(
        containerColor = Ink,
        snackbarHost = { SnackbarHost(snack) },
        bottomBar = {
            NavigationBar(containerColor = Surf) {
                listOf("🏠" to R.string.home, "🧾" to R.string.activity, "📊" to R.string.stats).forEachIndexed { i, p ->
                    NavigationBarItem(
                        selected = tab == i, onClick = { tab = i },
                        icon = { Text(p.first) }, label = { Text(stringResource(p.second)) },
                        colors = NavigationBarItemDefaults.colors(selectedTextColor = Gold, indicatorColor = Surf2)
                    )
                }
            }
        },
        floatingActionButton = {
            FloatingActionButton(onClick = { adding = true }, containerColor = Gold, contentColor = Dk) {
                Text("+", fontSize = 26.sp)
            }
        }
    ) { pad ->
        Box(Modifier.padding(pad).statusBarsPadding()) {
            when (tab) {
                0 -> HomeTab(vm, txs, { settings = true }, onDelete)
                1 -> ActivityTab(txs, onDelete)
                else -> StatsTab(txs)
            }
        }
    }
    if (adding) AddDialog({ adding = false }) { vm.add(it) }
    if (settings) SettingsDialog(vm) { settings = false }
}

// ---------- Tabs ----------
@Composable
fun HomeTab(vm: Vm, txs: List<Tx>, openSettings: () -> Unit, del: (Tx) -> Unit) {
    var now by remember { mutableStateOf(LocalDateTime.now()) }
    LaunchedEffect(Unit) { while (true) { now = LocalDateTime.now(); delay(1000) } }
    val ym = YearMonth.from(now)
    val month = txs.filter { YearMonth.from(LocalDate.ofEpochDay(it.day)) == ym }
    val inc = month.filter { it.income }.sumOf { it.amount }
    val ex = month.filter { !it.income }.sumOf { it.amount }
    val bal = txs.sumOf { if (it.income) it.amount else -it.amount }
    val left = ym.lengthOfMonth() - now.dayOfMonth + 1
    val safe = bal.coerceAtLeast(0.0) / left
    val g = when (now.hour) {
        in 5..11 -> "🌅" to R.string.g_morning
        in 12..14 -> "☀️" to R.string.g_midday
        in 15..17 -> "🌤️" to R.string.g_afternoon
        in 18..20 -> "🌇" to R.string.g_evening
        else -> "🌙" to R.string.g_night
    }
    LazyColumn(
        contentPadding = PaddingValues(16.dp, 12.dp, 16.dp, 96.dp),
        verticalArrangement = Arrangement.spacedBy(14.dp)
    ) {
        item {
            Row(Modifier.fillMaxWidth()) {
                Column(Modifier.weight(1f)) {
                    Text(now.format(DateTimeFormatter.ofPattern("EEEE, d MMMM yyyy")), color = Mute, fontSize = 13.sp)
                    Text("${g.first} ${stringResource(g.second)}", fontFamily = FontFamily.Serif,
                        fontSize = 26.sp, fontWeight = FontWeight.SemiBold)
                }
                TextButton(onClick = openSettings) { Text("⚙", fontSize = 20.sp) }
            }
            Row(verticalAlignment = Alignment.Bottom) {
                Text(now.format(DateTimeFormatter.ofPattern("h:mm")), fontFamily = FontFamily.Serif,
                    fontSize = 46.sp, fontWeight = FontWeight.SemiBold)
                Text(now.format(DateTimeFormatter.ofPattern(":ss a")), color = Gold, fontSize = 15.sp,
                    modifier = Modifier.padding(start = 6.dp, bottom = 8.dp))
            }
        }
        item {
            Box(
                Modifier.fillMaxWidth().clip(RoundedCornerShape(28.dp))
                    .background(Brush.linearGradient(listOf(Color(0xFFECC96F), Color(0xFFBB872B), Color(0xFF4D3511))))
                    .padding(22.dp)
            ) {
                Column {
                    Text(stringResource(R.string.balance), color = Dk.copy(alpha = 0.7f), fontSize = 13.sp)
                    Text(money(bal), color = Dk, fontFamily = FontFamily.Serif, fontSize = 40.sp, fontWeight = FontWeight.SemiBold)
                    Spacer(Modifier.height(16.dp))
                    Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) {
                        Column {
                            Text(stringResource(R.string.safe_today), color = Dk.copy(alpha = 0.7f), fontSize = 12.sp)
                            Text(money(safe), color = Dk, fontFamily = FontFamily.Serif, fontSize = 22.sp, fontWeight = FontWeight.SemiBold)
                        }
                        Column(horizontalAlignment = Alignment.End) {
                            Text(stringResource(R.string.days_left), color = Dk.copy(alpha = 0.7f), fontSize = 12.sp)
                            Text("$left", color = Dk, fontFamily = FontFamily.Serif, fontSize = 22.sp, fontWeight = FontWeight.SemiBold)
                        }
                    }
                }
            }
        }
        item {
            Row(horizontalArrangement = Arrangement.spacedBy(12.dp)) {
                listOf(Triple(R.string.income, inc, Mint), Triple(R.string.expense, ex, Rose)).forEach { t ->
                    Column(Modifier.weight(1f).clip(RoundedCornerShape(22.dp)).background(Surf).padding(16.dp)) {
                        Text(stringResource(t.first), color = t.third, fontSize = 13.sp)
                        Text(money(t.second), fontFamily = FontFamily.Serif, fontSize = 21.sp, fontWeight = FontWeight.SemiBold)
                    }
                }
            }
        }
        item {
            Column(Modifier.fillMaxWidth().clip(RoundedCornerShape(22.dp)).background(Surf).padding(18.dp)) {
                Text(stringResource(R.string.monthly_budget), color = Mute, fontSize = 13.sp)
                if (vm.budget > 0) {
                    val r = ex / vm.budget
                    Text(money(vm.budget), fontFamily = FontFamily.Serif, fontSize = 22.sp, fontWeight = FontWeight.SemiBold)
                    Spacer(Modifier.height(8.dp))
                    LinearProgressIndicator(
                        progress = { r.coerceIn(0.0, 1.0).toFloat() },
                        modifier = Modifier.fillMaxWidth().height(8.dp).clip(CircleShape),
                        color = if (r < 0.7) Mint else if (r < 1) Color(0xFFF5A524) else Rose,
                        trackColor = Surf2
                    )
                    Spacer(Modifier.height(6.dp))
                    Text(
                        if (r <= 1) stringResource(R.string.left_fmt, money(vm.budget - ex))
                        else stringResource(R.string.over_fmt, money(ex - vm.budget)),
                        color = Mute, fontSize = 13.sp
                    )
                } else Text(stringResource(R.string.budget_hint), fontSize = 14.sp)
            }
        }
        item { Text(stringResource(R.string.recent), fontWeight = FontWeight.SemiBold, fontSize = 16.sp) }
        if (txs.isEmpty()) item { Text(stringResource(R.string.nothing_yet), color = Mute) }
        items(txs.take(6), key = { it.id }) { TxRow(it, del) }
    }
}

@Composable
fun TxRow(t: Tx, del: (Tx) -> Unit) {
    val c = Cat.valueOf(t.cat)
    Row(
        Modifier.fillMaxWidth().clip(RoundedCornerShape(18.dp)).background(Surf).padding(12.dp),
        verticalAlignment = Alignment.CenterVertically
    ) {
        Box(Modifier.size(42.dp).clip(RoundedCornerShape(14.dp)).background(Surf2), contentAlignment = Alignment.Center) {
            Text(c.emoji, fontSize = 19.sp)
        }
        Column(Modifier.weight(1f).padding(horizontal = 12.dp)) {
            Text(t.note.ifBlank { stringResource(c.label) }, maxLines = 1)
            Text(LocalDate.ofEpochDay(t.day).format(DateTimeFormatter.ofPattern("d MMM")), color = Mute, fontSize = 12.sp)
        }
        Text((if (t.income) "+" else "−") + money(t.amount), color = if (t.income) Mint else Rose, fontWeight = FontWeight.SemiBold)
        TextButton(onClick = { del(t) }) { Text("🗑") }
    }
}

@Composable
fun ActivityTab(txs: List<Tx>, del: (Tx) -> Unit) {
    LazyColumn(
        contentPadding = PaddingValues(16.dp, 12.dp, 16.dp, 96.dp),
        verticalArrangement = Arrangement.spacedBy(10.dp)
    ) {
        item { Text(stringResource(R.string.activity), fontFamily = FontFamily.Serif, fontSize = 26.sp, fontWeight = FontWeight.SemiBold) }
        if (txs.isEmpty()) item { Text(stringResource(R.string.nothing_yet), color = Mute) }
        items(txs, key = { it.id }) { TxRow(it, del) }
    }
}

@Composable
fun StatsTab(txs: List<Tx>) {
    val ym = YearMonth.now()
    val by = txs.filter { !it.income && YearMonth.from(LocalDate.ofEpochDay(it.day)) == ym }
        .groupBy { it.cat }.map { e -> e.key to e.value.sumOf { x -> x.amount } }.sortedByDescending { it.second }
    val tot = by.sumOf { it.second }
    LazyColumn(
        contentPadding = PaddingValues(16.dp, 12.dp, 16.dp, 96.dp),
        verticalArrangement = Arrangement.spacedBy(14.dp)
    ) {
        item {
            Text(stringResource(R.string.this_month), fontFamily = FontFamily.Serif, fontSize = 26.sp, fontWeight = FontWeight.SemiBold)
            Text(money(tot), color = Gold, fontFamily = FontFamily.Serif, fontSize = 34.sp, fontWeight = FontWeight.SemiBold)
        }
        if (by.isEmpty()) item { Text(stringResource(R.string.no_data), color = Mute) }
        items(by, key = { it.first }) { p ->
            val c = Cat.valueOf(p.first)
            Column {
                Row {
                    Text(c.emoji + " " + stringResource(c.label), Modifier.weight(1f))
                    Text(money(p.second))
                }
                Spacer(Modifier.height(6.dp))
                LinearProgressIndicator(
                    progress = { (p.second / tot).toFloat() },
                    modifier = Modifier.fillMaxWidth().height(8.dp).clip(CircleShape),
                    color = Gold, trackColor = Surf2
                )
            }
        }
    }
}

// ---------- Dialogs ----------
@Composable
fun AddDialog(close: () -> Unit, save: (Tx) -> Unit) {
    var inc by remember { mutableStateOf(false) }
    var amt by remember { mutableStateOf("") }
    var note by remember { mutableStateOf("") }
    var cat by remember { mutableStateOf(Cat.FOOD) }
    val cats = Cat.values().filter { it.income == inc }
    Dialog(onDismissRequest = close) {
        Card(colors = CardDefaults.cardColors(containerColor = Surf), shape = RoundedCornerShape(26.dp)) {
            Column(Modifier.padding(20.dp).verticalScroll(rememberScrollState()), verticalArrangement = Arrangement.spacedBy(12.dp)) {
                Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    FilterChip(!inc, { inc = false; cat = Cat.FOOD }, { Text(stringResource(R.string.expense)) })
                    FilterChip(inc, { inc = true; cat = Cat.FROM_HOME }, { Text(stringResource(R.string.income)) })
                }
                OutlinedTextField(
                    value = amt, onValueChange = { v -> amt = v.filter { ch -> ch.isDigit() || ch == '.' } },
                    label = { Text(stringResource(R.string.amount)) }, singleLine = true,
                    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Decimal),
                    modifier = Modifier.fillMaxWidth()
                )
                cats.chunked(4).forEach { row ->
                    Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                        row.forEach { c ->
                            Column(
                                Modifier.weight(1f).clip(RoundedCornerShape(14.dp)).background(Surf2)
                                    .border(1.5.dp, if (c == cat) Gold else Color.Transparent, RoundedCornerShape(14.dp))
                                    .clickable { cat = c }.padding(vertical = 8.dp),
                                horizontalAlignment = Alignment.CenterHorizontally
                            ) {
                                Text(c.emoji, fontSize = 20.sp)
                                Text(stringResource(c.label), fontSize = 10.sp, maxLines = 1)
                            }
                        }
                        repeat(4 - row.size) { Spacer(Modifier.weight(1f)) }
                    }
                }
                OutlinedTextField(
                    value = note, onValueChange = { note = it },
                    label = { Text(stringResource(R.string.note)) }, singleLine = true,
                    modifier = Modifier.fillMaxWidth()
                )
                Row(horizontalArrangement = Arrangement.spacedBy(8.dp), verticalAlignment = Alignment.CenterVertically) {
                    TextButton(onClick = close) { Text(stringResource(R.string.cancel)) }
                    Button(
                        onClick = {
                            val a = amt.toDoubleOrNull()
                            if (a != null && a > 0) {
                                save(Tx(income = inc, amount = a, cat = cat.name, note = note.trim(),
                                    day = LocalDate.now().toEpochDay(), ts = System.currentTimeMillis()))
                                close()
                            }
                        },
                        colors = ButtonDefaults.buttonColors(containerColor = Gold, contentColor = Dk),
                        modifier = Modifier.weight(1f)
                    ) { Text(stringResource(R.string.save)) }
                }
            }
        }
    }
}

@Composable
fun SettingsDialog(vm: Vm, close: () -> Unit) {
    var bud by remember { mutableStateOf(if (vm.budget > 0) vm.budget.toLong().toString() else "") }
    var ask by remember { mutableStateOf(false) }
    Dialog(onDismissRequest = close) {
        Card(colors = CardDefaults.cardColors(containerColor = Surf), shape = RoundedCornerShape(26.dp)) {
            Column(Modifier.padding(20.dp).verticalScroll(rememberScrollState()), verticalArrangement = Arrangement.spacedBy(14.dp)) {
                Text(stringResource(R.string.settings), fontFamily = FontFamily.Serif, fontSize = 22.sp, fontWeight = FontWeight.SemiBold)
                Text(stringResource(R.string.language), color = Mute, fontSize = 13.sp)
                Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                    OutlinedButton(onClick = { AppCompatDelegate.setApplicationLocales(LocaleListCompat.forLanguageTags("en")) }) { Text("English") }
                    OutlinedButton(onClick = { AppCompatDelegate.setApplicationLocales(LocaleListCompat.forLanguageTags("bn")) }) { Text("বাংলা") }
                }
                Row(verticalAlignment = Alignment.CenterVertically) {
                    Text(stringResource(R.string.app_lock), Modifier.weight(1f))
                    Switch(checked = vm.lock, onCheckedChange = { vm.setLock(it) })
                }
                OutlinedTextField(
                    value = bud,
                    onValueChange = { v -> bud = v.filter { ch -> ch.isDigit() }; vm.setBudget(bud.toDoubleOrNull() ?: 0.0) },
                    label = { Text(stringResource(R.string.monthly_budget)) }, singleLine = true,
                    keyboardOptions = KeyboardOptions(keyboardType = KeyboardType.Number),
                    modifier = Modifier.fillMaxWidth()
                )
                OutlinedButton(onClick = { ask = true }, colors = ButtonDefaults.outlinedButtonColors(contentColor = Rose)) {
                    Text(stringResource(R.string.erase_all))
                }
                TextButton(onClick = close) { Text(stringResource(R.string.close)) }
            }
        }
    }
    if (ask) AlertDialog(
        onDismissRequest = { ask = false },
        title = { Text(stringResource(R.string.erase_all)) },
        text = { Text(stringResource(R.string.erase_confirm)) },
        confirmButton = { TextButton(onClick = { vm.wipe(); ask = false; close() }) { Text(stringResource(R.string.erase_yes), color = Rose) } },
        dismissButton = { TextButton(onClick = { ask = false }) { Text(stringResource(R.string.cancel)) } }
    )
}
```

## 8. `app/src/main/res/values/themes.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <color name="ic_bg">#0C1118</color>
    <style name="Theme.BV" parent="Theme.AppCompat.DayNight.NoActionBar">
        <item name="android:windowBackground">@color/ic_bg</item>
    </style>
</resources>
```

## 9. `app/src/main/res/values/strings.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">Budget Vault</string>
    <string name="home">Home</string>
    <string name="activity">Activity</string>
    <string name="stats">Stats</string>
    <string name="settings">Settings</string>
    <string name="unlock">Unlock</string>
    <string name="g_morning">Good morning</string>
    <string name="g_midday">Good midday</string>
    <string name="g_afternoon">Good afternoon</string>
    <string name="g_evening">Good evening</string>
    <string name="g_night">Good night</string>
    <string name="balance">Total balance</string>
    <string name="safe_today">Safe to spend today</string>
    <string name="days_left">Days left this month</string>
    <string name="income">Income</string>
    <string name="expense">Expense</string>
    <string name="monthly_budget">Monthly budget</string>
    <string name="left_fmt">%1$s left this month</string>
    <string name="over_fmt">%1$s over budget</string>
    <string name="budget_hint">Set a monthly budget in Settings to track it</string>
    <string name="recent">Recent transactions</string>
    <string name="nothing_yet">Nothing yet. Tap + to add your first expense or income.</string>
    <string name="amount">Amount</string>
    <string name="note">Note (optional)</string>
    <string name="save">Save</string>
    <string name="cancel">Cancel</string>
    <string name="close">Close</string>
    <string name="language">Language</string>
    <string name="app_lock">Lock app with fingerprint or screen lock</string>
    <string name="erase_all">Erase all data</string>
    <string name="erase_confirm">This deletes every transaction on this phone and cannot be undone.</string>
    <string name="erase_yes">Erase everything</string>
    <string name="deleted">Transaction deleted</string>
    <string name="undo">Undo</string>
    <string name="this_month">This month</string>
    <string name="no_data">No expenses this month yet.</string>
    <string name="c_food">Food</string>
    <string name="c_bazar">Bazar</string>
    <string name="c_rent">Rent</string>
    <string name="c_wifi">Wifi</string>
    <string name="c_transport">Transport</string>
    <string name="c_laundry">Laundry</string>
    <string name="c_trip">Home trip</string>
    <string name="c_recharge">Recharge</string>
    <string name="c_study">Study</string>
    <string name="c_health">Health</string>
    <string name="c_fun">Fun</string>
    <string name="c_other">Other</string>
    <string name="c_fromhome">From home</string>
    <string name="c_salary">Salary</string>
    <string name="c_tuition">Tuition</string>
    <string name="c_gift">Gift</string>
</resources>
```

## 10. `app/src/main/res/values-bn/strings.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">বাজেট ভল্ট</string>
    <string name="home">হোম</string>
    <string name="activity">লেনদেন</string>
    <string name="stats">পরিসংখ্যান</string>
    <string name="settings">সেটিংস</string>
    <string name="unlock">খুলুন</string>
    <string name="g_morning">শুভ সকাল</string>
    <string name="g_midday">শুভ দুপুর</string>
    <string name="g_afternoon">শুভ বিকাল</string>
    <string name="g_evening">শুভ সন্ধ্যা</string>
    <string name="g_night">শুভ রাত্রি</string>
    <string name="balance">মোট ব্যালেন্স</string>
    <string name="safe_today">আজকের নিরাপদ খরচ</string>
    <string name="days_left">মাসের বাকি দিন</string>
    <string name="income">আয়</string>
    <string name="expense">খরচ</string>
    <string name="monthly_budget">মাসিক বাজেট</string>
    <string name="left_fmt">এই মাসে %1$s বাকি</string>
    <string name="over_fmt">বাজেটের চেয়ে %1$s বেশি</string>
    <string name="budget_hint">সেটিংসে মাসিক বাজেট ঠিক করুন</string>
    <string name="recent">সাম্প্রতিক লেনদেন</string>
    <string name="nothing_yet">এখনও কিছু নেই। + চেপে প্রথম খরচ বা আয় যোগ করুন।</string>
    <string name="amount">টাকার পরিমাণ</string>
    <string name="note">নোট (ঐচ্ছিক)</string>
    <string name="save">সেভ করুন</string>
    <string name="cancel">বাতিল</string>
    <string name="close">বন্ধ করুন</string>
    <string name="language">ভাষা</string>
    <string name="app_lock">ফিঙ্গারপ্রিন্ট বা স্ক্রিন লক দিয়ে অ্যাপ লক</string>
    <string name="erase_all">সব ডেটা মুছুন</string>
    <string name="erase_confirm">এই ফোনের সব লেনদেন মুছে যাবে, আর ফেরানো যাবে না।</string>
    <string name="erase_yes">সব মুছে ফেলুন</string>
    <string name="deleted">লেনদেন মুছেছে</string>
    <string name="undo">ফিরিয়ে আনুন</string>
    <string name="this_month">এই মাস</string>
    <string name="no_data">এই মাসে এখনও কোনো খরচ নেই।</string>
    <string name="c_food">খাওয়া</string>
    <string name="c_bazar">বাজার</string>
    <string name="c_rent">বাসাভাড়া</string>
    <string name="c_wifi">ওয়াইফাই</string>
    <string name="c_transport">যাতায়াত</string>
    <string name="c_laundry">লন্ড্রি</string>
    <string name="c_trip">বাড়ি যাওয়া</string>
    <string name="c_recharge">রিচার্জ</string>
    <string name="c_study">পড়াশোনা</string>
    <string name="c_health">স্বাস্থ্য</string>
    <string name="c_fun">বিনোদন</string>
    <string name="c_other">অন্যান্য</string>
    <string name="c_fromhome">বাড়ি থেকে</string>
    <string name="c_salary">বেতন</string>
    <string name="c_tuition">টিউশনি</string>
    <string name="c_gift">উপহার</string>
</resources>
```

## 11. `app/src/main/res/xml/locales_config.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<locale-config xmlns:android="http://schemas.android.com/apk/res/android">
    <locale android:name="en" />
    <locale android:name="bn" />
</locale-config>
```

## 12. `app/src/main/res/drawable/ic_fg.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="108dp" android:height="108dp" android:viewportWidth="108" android:viewportHeight="108">
    <path android:fillColor="#E6B64C" android:pathData="M32,40h44a6,6 0,0 1,6,6v24a6,6 0,0 1,-6,6H32a6,6 0,0 1,-6,-6V46a6,6 0,0 1,6,-6z" />
    <path android:fillColor="#0C1118" android:pathData="M60,54h22v12H60z" />
</vector>
```

## 13. `app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml`

```xml
<?xml version="1.0" encoding="utf-8"?>
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
    <background android:drawable="@color/ic_bg" />
    <foreground android:drawable="@drawable/ic_fg" />
</adaptive-icon>
```
