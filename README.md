# weather-life
Weather Life Android App
import os, textwrap, zipfile, pathlib

root = "/mnt/data/WeatherLife"
files = {
"settings.gradle.kts": r'''
pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories { google(); mavenCentral() }
}
rootProject.name = "WeatherLife"
include(":app")
''',
"build.gradle.kts": r'''
plugins {
    id("com.android.application") version "8.7.3" apply false
    id("org.jetbrains.kotlin.android") version "2.0.21" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.0.21" apply false
}
''',
"gradle.properties": r'''
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
android.nonTransitiveRClass=true
''',
"app/build.gradle.kts": r'''
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
}
android {
    namespace = "com.weatherlife.app"
    compileSdk = 35
    defaultConfig {
        applicationId = "com.weatherlife.app"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "1.0"
    }
    buildFeatures { compose = true }
}
dependencies {
    implementation(platform("androidx.compose:compose-bom:2024.12.01"))
    implementation("androidx.activity:activity-compose:1.10.0")
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.ui:ui-tooling-preview")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.compose.material:material-icons-extended")
    implementation("androidx.lifecycle:lifecycle-runtime-ktx:2.8.7")
    implementation("androidx.work:work-runtime-ktx:2.10.0")
    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.9.0")
    debugImplementation("androidx.compose.ui:ui-tooling")
}
''',
"app/src/main/AndroidManifest.xml": r'''
<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.INTERNET" />
    <uses-permission android:name="android.permission.POST_NOTIFICATIONS" />
    <application
        android:allowBackup="true"
        android:label="Weather Life"
        android:theme="@android:style/Theme.Material.Light.NoActionBar"
        android:usesCleartextTraffic="false">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
''',
"app/src/main/java/com/weatherlife/app/MainActivity.kt": r'''
package com.weatherlife.app

import android.Manifest
import android.app.NotificationChannel
import android.app.NotificationManager
import android.content.Context
import android.content.pm.PackageManager
import android.os.Build
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.lazy.LazyColumn
import androidx.compose.foundation.lazy.items
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.material.icons.Icons
import androidx.compose.material.icons.filled.Add
import androidx.compose.material.icons.filled.Cloud
import androidx.compose.material.icons.filled.Delete
import androidx.compose.material.icons.filled.Notifications
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.unit.dp
import androidx.work.*
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import org.json.JSONObject
import java.net.URL
import java.net.URLEncoder
import java.time.Duration
import java.time.LocalDateTime
import java.time.LocalTime
import java.util.concurrent.TimeUnit

data class City(val name: String, val lat: Double, val lon: Double)
data class Weather(
    val temperature: Double, val feels: Double, val humidity: Int,
    val wind: Double, val rain: Int, val code: Int
)

private val taiwanCities = listOf(
    City("台北市",25.0330,121.5654), City("新北市",25.0169,121.4628),
    City("基隆市",25.1276,121.7392), City("桃園市",24.9937,121.3010),
    City("新竹市",24.8138,120.9675), City("新竹縣",24.8387,121.0177),
    City("苗栗縣",24.5602,120.8214), City("台中市",24.1477,120.6736),
    City("彰化縣",24.0518,120.5161), City("南投縣",23.9609,120.9719),
    City("雲林縣",23.7092,120.4313), City("嘉義市",23.4801,120.4491),
    City("嘉義縣",23.4518,120.2555), City("台南市",22.9999,120.2269),
    City("高雄市",22.6273,120.3014), City("屏東縣",22.5519,120.5487),
    City("宜蘭縣",24.7021,121.7378), City("花蓮縣",23.9872,121.6015),
    City("台東縣",22.7972,121.0714), City("澎湖縣",23.5711,119.5793),
    City("金門縣",24.4493,118.3767), City("連江縣",26.1605,119.9510)
)

class MainActivity : ComponentActivity() {
    private val requestPermission = registerForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { }
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        createChannel(this)
        if (Build.VERSION.SDK_INT >= 33 &&
            checkSelfPermission(Manifest.permission.POST_NOTIFICATIONS) != PackageManager.PERMISSION_GRANTED) {
            requestPermission.launch(Manifest.permission.POST_NOTIFICATIONS)
        }
        scheduleJobs(this)
        setContent { WeatherLifeApp(this) }
    }
}

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun WeatherLifeApp(context: Context) {
    val prefs = remember { context.getSharedPreferences("weatherlife", Context.MODE_PRIVATE) }
    var selected by remember {
        mutableStateOf(prefs.getStringSet("cities", setOf("高雄市"))?.toMutableSet() ?: mutableSetOf("高雄市"))
    }
    var menu by remember { mutableStateOf(false) }
    var chosen by remember { mutableStateOf("台北市") }
    var loading by remember { mutableStateOf(false) }
    var weatherMap by remember { mutableStateOf<Map<String, Weather>>(emptyMap()) }
    var message by remember { mutableStateOf("選擇城市後即可查看天氣與出門建議。") }

    fun saveCities() {
        prefs.edit().putStringSet("cities", selected.toSet()).apply()
    }
    LaunchedEffect(selected.toSet()) {
        loading = true
        val result = mutableMapOf<String, Weather>()
        selected.forEach { name ->
            val city = taiwanCities.find { it.name == name }
            if (city != null) runCatching { fetchWeather(city) }.getOrNull()?.let { result[name] = it }
        }
        weatherMap = result
        loading = false
        if (result.isEmpty()) message = "目前無法取得天氣資料，請檢查網路後重試。"
    }

    MaterialTheme(
        colorScheme = lightColorScheme(
            primary = Color(0xFF477D91), secondary = Color(0xFF79A9B7),
            background = Color(0xFFF5F8FA), surface = Color.White
        )
    ) {
        Scaffold(
            topBar = {
                TopAppBar(
                    title = { Column { Text("Weather Life"); Text("你的個人天氣管家", style = MaterialTheme.typography.labelSmall, color = Color.Gray) } },
                    actions = { Icon(Icons.Default.Notifications, contentDescription = "每日 07:00 通知", modifier = Modifier.padding(end = 16.dp)) }
                )
            },
            containerColor = Color(0xFFF5F8FA)
        ) { padding ->
            LazyColumn(
                modifier = Modifier.fillMaxSize().padding(padding),
                contentPadding = PaddingValues(16.dp),
                verticalArrangement = Arrangement.spacedBy(12.dp)
            ) {
                item {
                    Card(shape = RoundedCornerShape(22.dp), colors = CardDefaults.cardColors(containerColor = Color.White)) {
                        Column(Modifier.padding(16.dp), verticalArrangement = Arrangement.spacedBy(10.dp)) {
                            Text("我的城市", style = MaterialTheme.typography.titleLarge)
                            Row(verticalAlignment = Alignment.CenterVertically) {
                                Box {
                                    OutlinedButton(onClick = { menu = true }) { Icon(Icons.Default.Add, null); Text("新增城市") }
                                    DropdownMenu(expanded = menu, onDismissRequest = { menu = false }) {
                                        taiwanCities.filter { it.name !in selected }.forEach { city ->
                                            DropdownMenuItem(text = { Text(city.name) }, onClick = {
                                                selected = (selected + city.name).toMutableSet()
                                                saveCities(); menu = false
                                            })
                                        }
                                    }
                                }
                                Spacer(Modifier.width(8.dp))
                                if (loading) CircularProgressIndicator(Modifier.size(20.dp), strokeWidth = 2.dp)
                            }
                            selected.forEach { city ->
                                Row(Modifier.fillMaxWidth(), verticalAlignment = Alignment.CenterVertically) {
                                    Text(city, modifier = Modifier.weight(1f), style = MaterialTheme.typography.titleMedium)
                                    IconButton(onClick = {
                                        if (selected.size > 1) {
                                            selected = (selected - city).toMutableSet()
                                            saveCities()
                                        }
                                    }) { Icon(Icons.Default.Delete, contentDescription = "移除城市", tint = Color.Gray) }
                                }
                                weatherMap[city]?.let { w -> WeatherCard(city, w) }
                            }
                            Text(message, color = Color.Gray, style = MaterialTheme.typography.bodySmall)
                        }
                    }
                }
                item {
                    Card(shape = RoundedCornerShape(22.dp), colors = CardDefaults.cardColors(containerColor = Color(0xFFEAF3F6))) {
                        Column(Modifier.padding(16.dp), verticalArrangement = Arrangement.spacedBy(8.dp)) {
                            Text("今日出門準備", style = MaterialTheme.typography.titleLarge, color = Color(0xFF294C5E))
                            AdviceRow("穿著", "依體感溫度增加或減少衣物")
                            AdviceRow("雨具", "降雨機率偏高時攜帶折疊傘")
                            AdviceRow("乾燥肌", "冬季或換季準備乳液、護唇膏")
                            AdviceRow("喉嚨與頸部", "低溫或強風時準備圍巾，隨身帶水")
                        }
                    }
                }
                item {
                    Text("通知設定：每天 07:00；天氣變化每 3 小時檢查一次。Android 省電機制可能使通知延遲。", color = Color.Gray, style = MaterialTheme.typography.bodySmall)
                }
            }
        }
    }
}

@Composable
fun WeatherCard(city: String, w: Weather) {
    Column(Modifier.fillMaxWidth().background(Color(0xFFF4F8FA), RoundedCornerShape(16.dp)).padding(12.dp)) {
        Row(verticalAlignment = Alignment.CenterVertically) {
            Icon(Icons.Default.Cloud, contentDescription = null, tint = Color(0xFF477D91))
            Spacer(Modifier.width(8.dp))
            Text("${w.temperature.toInt()}°C", style = MaterialTheme.typography.headlineMedium)
            Spacer(Modifier.weight(1f))
            Text(weatherText(w.code), color = Color.Gray)
        }
        Spacer(Modifier.height(8.dp))
        Row(Modifier.fillMaxWidth(), horizontalArrangement = Arrangement.SpaceBetween) {
            Text("體感 ${w.feels.toInt()}°")
            Text("濕度 ${w.humidity}%")
            Text("風速 ${w.wind.toInt()} km/h")
            Text("降雨 ${w.rain}%")
        }
    }
}
@Composable
fun AdviceRow(title: String, detail: String) {
    Row(verticalAlignment = Alignment.Top) {
        Text("•", color = Color(0xFF477D91))
        Spacer(Modifier.width(8.dp))
        Column {
            Text(title, style = MaterialTheme.typography.titleSmall, color = Color(0xFF294C5E))
            Text(detail, style = MaterialTheme.typography.bodySmall, color = Color.DarkGray)
        }
    }
}

suspend fun fetchWeather(city: City): Weather = withContext(Dispatchers.IO) {
    val url = "https://api.open-meteo.com/v1/forecast?latitude=${city.lat}&longitude=${city.lon}&current=temperature_2m,relative_humidity_2m,apparent_temperature,precipitation_probability,wind_speed_10m,weather_code&timezone=Asia%2FTaipei"
    val json = JSONObject(URL(url).readText())
    val c = json.getJSONObject("current")
    Weather(
        c.optDouble("temperature_2m"), c.optDouble("apparent_temperature"),
        c.optInt("relative_humidity_2m"), c.optDouble("wind_speed_10m"),
        c.optInt("precipitation_probability"), c.optInt("weather_code")
    )
}
fun weatherText(code: Int) = when (code) {
    0 -> "晴朗"
    1,2 -> "晴時多雲"
    3 -> "多雲"
    45,48 -> "有霧"
    in 51..67 -> "有雨"
    in 71..77 -> "降雪"
    in 80..82 -> "陣雨"
    in 95..99 -> "雷雨"
    else -> "天氣變化"
}
''',
"app/src/main/java/com/weatherlife/app/WeatherNotifications.kt": r'''
package com.weatherlife.app

import android.app.NotificationChannel
import android.app.NotificationManager
import android.content.Context
import androidx.core.app.NotificationCompat
import androidx.core.app.NotificationManagerCompat
import androidx.work.*
import kotlinx.coroutines.Dispatchers
import kotlinx.coroutines.withContext
import org.json.JSONObject
import java.net.URL
import java.time.Duration
import java.time.LocalDateTime
import java.time.LocalTime
import java.util.concurrent.TimeUnit

const val CHANNEL_ID = "weatherlife_daily"

fun createChannel(context: Context) {
    val manager = context.getSystemService(Context.NOTIFICATION_SERVICE) as NotificationManager
    manager.createNotificationChannel(NotificationChannel(CHANNEL_ID, "天氣與出門提醒", NotificationManager.IMPORTANCE_DEFAULT))
}

fun scheduleJobs(context: Context) {
    val now = LocalDateTime.now()
    var next = now.toLocalDate().atTime(7, 0)
    if (!next.isAfter(now)) next = next.plusDays(1)
    val delay = Duration.between(now, next).toMillis()
    val morning = OneTimeWorkRequestBuilder<MorningWorker>().setInitialDelay(delay, TimeUnit.MILLISECONDS).build()
    WorkManager.getInstance(context).enqueueUniqueWork("morning_7am", ExistingWorkPolicy.REPLACE, morning)

    val checks = PeriodicWorkRequestBuilder<WeatherChangeWorker>(3, TimeUnit.HOURS).build()
    WorkManager.getInstance(context).enqueueUniquePeriodicWork("weather_change_check", ExistingPeriodicWorkPolicy.KEEP, checks)
}

class MorningWorker(ctx: Context, params: WorkerParameters) : Worker(ctx, params) {
    override fun doWork(): Result {
        val cities = applicationContext.getSharedPreferences("weatherlife", Context.MODE_PRIVATE)
            .getStringSet("cities", setOf("高雄市")) ?: setOf("高雄市")
        val first = cities.firstOrNull() ?: "高雄市"
        sendNotification(applicationContext, 1001, "早安！$first 今日出門提醒",
            "出門前查看穿著、雨具、乳液、護唇膏與飲用水。")
        scheduleNextMorning(applicationContext)
        return Result.success()
    }
}
fun scheduleNextMorning(context: Context) {
    val now = LocalDateTime.now()
    val next = now.toLocalDate().plusDays(1).atTime(7,0)
    val req = OneTimeWorkRequestBuilder<MorningWorker>().setInitialDelay(Duration.between(now,next).toMillis(), TimeUnit.MILLISECONDS).build()
    WorkManager.getInstance(context).enqueueUniqueWork("morning_7am", ExistingWorkPolicy.REPLACE, req)
}

class WeatherChangeWorker(ctx: Context, params: WorkerParameters) : CoroutineWorker(ctx, params) {
    override suspend fun doWork(): Result = withContext(Dispatchers.IO) {
        val prefs = applicationContext.getSharedPreferences("weatherlife", Context.MODE_PRIVATE)
        val cities = prefs.getStringSet("cities", setOf("高雄市")) ?: setOf("高雄市")
        for (name in cities) {
            val city = taiwanCities.find { it.name == name } ?: continue
            runCatching {
                val url = "https://api.open-meteo.com/v1/forecast?latitude=${city.lat}&longitude=${city.lon}&current=temperature_2m,relative_humidity_2m,wind_speed_10m,precipitation_probability,weather_code&hourly=precipitation_probability&forecast_days=1&timezone=Asia%2FTaipei"
                val json = JSONObject(URL(url).readText())
                val c = json.getJSONObject("current")
                val temp = c.optDouble("temperature_2m")
                val humidity = c.optInt("relative_humidity_2m")
                val wind = c.optDouble("wind_speed_10m")
                val rain = c.optInt("precipitation_probability")
                val alerts = mutableListOf<String>()
                if (rain >= 60) alerts += "降雨機率偏高，記得帶雨具"
                if (wind >= 30) alerts += "風勢較強，留意騎乘安全及頸部保暖"
                if (humidity <= 40) alerts += "環境較乾燥，記得補水並做好保濕"
                if (temp <= 18) alerts += "氣溫偏低，建議增加衣物並保護頸部"
                if (alerts.isNotEmpty()) {
                    val key = "${name}_${alerts.joinToString().hashCode()}_${java.time.LocalDate.now()}"
                    val last = prefs.getLong(key, 0L)
                    val now = System.currentTimeMillis()
                    if (now - last > TimeUnit.HOURS.toMillis(6)) {
                        sendNotification(applicationContext, key.hashCode(), "$name 天氣提醒", alerts.joinToString("；"))
                        prefs.edit().putLong(key, now).apply()
                    }
                }
            }
        }
        Result.success()
    }
}

fun sendNotification(context: Context, id: Int, title: String, body: String) {
    val notification = NotificationCompat.Builder(context, CHANNEL_ID)
        .setSmallIcon(android.R.drawable.ic_dialog_info)
        .setContentTitle(title).setContentText(body)
        .setStyle(NotificationCompat.BigTextStyle().bigText(body))
        .setPriority(NotificationCompat.PRIORITY_DEFAULT).setAutoCancel(true).build()
    runCatching { NotificationManagerCompat.from(context).notify(id, notification) }
}
'''
}
for rel, content in files.items():
    path = os.path.join(root, rel)
    os.makedirs(os.path.dirname(path), exist_ok=True)
    with open(path, "w", encoding="utf-8") as f:
        f.write(textwrap.dedent(content).strip() + "\n")

readme = """# Weather Life V1.0 — Android Studio 專案

## 功能雛形
- 台灣縣市多城市管理（新增、移除）
- Open-Meteo 即時天氣資料
- 簡約淺色 Compose 介面
- 每日 07:00 通知排程
- 每 3 小時背景檢查天氣變化
- 降雨、低溫、強風、低濕度提醒與 6 小時去重
- 乾燥肌、喉嚨與頸部保護建議

## 建置方式
1. 安裝 Android Studio（建議最新穩定版）。
2. 解壓縮專案，Android Studio 選擇 Open，開啟 `WeatherLife` 資料夾。
3. 等待 Gradle Sync，安裝 Android SDK 35。
4. 連接 Android 手機，允許 USB 偵錯，或使用模擬器。
5. 選擇 Build > Build Bundle(s) / APK(s) > Build APK(s)。
6. APK 通常會輸出到 `app/build/outputs/apk/debug/app-debug.apk`。

## 重要限制與下一步
- 這是可在 Android Studio 開啟的第一版原始碼專案，不是已編譯 APK。
- 本執行環境沒有 Android SDK、Gradle 或 adb，因此無法在此直接編譯與實機測試。
- 目前城市座標採縣市代表座標；不是區里級定位。
- 目前天氣變化通知採 3 小時 WorkManager 週期檢查，Android 可能延遲執行；不是即時推播。
- 目前每日通知會以裝置當地時間排程，需允許通知權限並關閉過度限制背景執行的省電設定。
- 第一版通知是規則式提醒，不是醫療診斷。喉嚨乾燥若持續或伴隨其他症狀，應尋求醫療評估。
- 正式發布前建議補上錯誤狀態、API 快取、單元測試、隱私權說明、圖示與實機測試。
"""
with open(os.path.join(root, "README.md"), "w", encoding="utf-8") as f:
    f.write(readme)

zip_path = "/mnt/data/WeatherLife_V1_Android_Project.zip"
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for base, dirs, names in os.walk(root):
        for name in names:
            p = os.path.join(base, name)
            z.write(p, os.path.relpath(p, "/mnt/data"))
print("已建立專案 ZIP：", zip_path)
print("專案檔案數：", sum(len(n) for _,_,n in os.walk(root)))


name: Weather Life Android APK

on:
  workflow_dispatch:
  push:
    paths:
      - 'WeatherLife_V1_Android_Project.zip'
      - '.github/workflows/android.yml'

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - name: Set up Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extract Android project
        run: |
          mkdir -p extracted
          unzip -q WeatherLife_V1_Android_Project.zip -d extracted
          PROJECT_FILE=$(find extracted -name settings.gradle.kts -print -quit)
          if [ -z "$PROJECT_FILE" ]; then
            echo "找不到 settings.gradle.kts"
            exit 1
          fi
          echo "PROJECT_DIR=$(dirname "$PROJECT_FILE")" >> "$GITHUB_ENV"

      - name: Build debug APK
        run: gradle -p "$PROJECT_DIR" assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: Weather-Life-APK
          path: '**/build/outputs/apk/debug/*.apk'
          if-no-files-found: error
