# Oxva 
yaml
name: Build DNA Configurator APK

on:
  push:
    branches: [ "main", "master" ]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          java-version: '17'
          distribution: 'temurin'

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.7'

      - name: Build Debug APK
        run: gradle assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: oxva-dna-tool-apk
          path: app/build/outputs/apk/debug/app-debug.apk
Используйте код с осторожностью.
2. settings.gradle
groovy
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "OxvaDnaTool"
include ':app'
Используйте код с осторожностью.
3. build.gradle
groovy
plugins {
    id 'com.android.application' version '8.5.0' apply false
    id 'org.jetbrains.kotlin.android' version '1.9.24' apply false
}
Используйте код с осторожностью.
4. gradle.properties
properties
org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
Используйте код с осторожностью.
5. app/build.gradle
groovy
plugins {
    id 'com.android.application'
    id 'org.jetbrains.kotlin.android'
}

android {
    namespace 'com.example.oxvadnatool'
    compileSdk 34

    defaultConfig {
        applicationId "com.example.oxvadnatool"
        minSdk 24
        targetSdk 34
        versionCode 1
        versionName "1.0"
    }

    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }
    kotlinOptions {
        jvmTarget = '17'
    }
}

dependencies {
    implementation 'androidx.core:core-ktx:1.13.1'
    implementation 'androidx.appcompat:appcompat:1.7.0'
    implementation 'com.google.android.material:material:1.12.0'
}
Используйте код с осторожностью.
6. app/src/main/AndroidManifest.xml
(Внимание: исправлена ссылка xmlns:android для корректной сборки в Gradle)
xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://android.com">

    <uses-feature android:name="android.hardware.usb.host" android:required="true" />

    <application
        android:allowBackup="true"
        android:label="OXVA DNA Tool"
        android:supportsRtl="true"
        android:theme="@style/Theme.MaterialComponents.DayNight.DarkActionBar">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
            <intent-filter>
                <action android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED" />
            </intent-filter>
            <meta-data
                android:name="android.hardware.usb.action.USB_DEVICE_ATTACHED"
                android:resource="@xml/device_filter" />
        </activity>
    </application>
</manifest>
Используйте код с осторожностью.
7. app/src/main/res/xml/device_filter.xml
xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <!-- Evolv DNA VID = 0x268B (9867) -->
    <usb-device vendor-id="9867" />
</resources>
Используйте код с осторожностью.
8. app/src/main/java/com/example/oxvadnatool/MainActivity.kt
kotlin
package com.example.oxvadnatool

import android.app.PendingIntent
import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.content.IntentFilter
import android.hardware.usb.*
import android.os.Build
import android.os.Bundle
import android.widget.*
import androidx.appcompat.app.AppCompatActivity
import kotlin.concurrent.thread

class MainActivity : AppCompatActivity() {

    private lateinit var usbManager: UsbManager
    private lateinit var logText: TextView
    private lateinit var hexInput: EditText
    private var connection: UsbDeviceConnection? = null
    private var hidInterface: UsbInterface? = null
    private var endpointIn: UsbEndpoint? = null
    private var endpointOut: UsbEndpoint? = null

    private val ACTION_USB_PERMISSION = "com.example.oxvadnatool.USB_PERMISSION"

    private val usbReceiver = object : BroadcastReceiver() {
        override fun onReceive(context: Context, intent: Intent) {
            if (ACTION_USB_PERMISSION == intent.action) {
                synchronized(this) {
                    val device: UsbDevice? = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
                        intent.getParcelableExtra(UsbManager.EXTRA_DEVICE, UsbDevice::class.java)
                    } else {
                        @Suppress("DEPRECATION")
                        intent.getParcelableExtra(UsbManager.EXTRA_DEVICE)
                    }

                    if (intent.getBooleanExtra(UsbManager.EXTRA_PERMISSION_GRANTED, false)) {
                        device?.let { openHidConnection(it) }
                    } else {
                        appendLog("[!] Доступ к USB отклонён.")
                    }
                }
            }
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val root = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(36, 36, 36, 36)
        }

        val btnConnect = Button(this).apply { text = "1. Подключить OXVA DNA" }
        hexInput = EditText(this).apply {
            hint = "HEX-команда (например: 01 00 00)"
            setText("01 00 00")
        }
        val btnSend = Button(this).apply { text = "2. Отправить 64-байтный HID-пакет" }
        val btnRead = Button(this).apply { text = "3. Прочитать ответ от чипа" }

        val scrollView = ScrollView(this)
        logText = TextView(this).apply {
            textSize = 13f
            setPadding(0, 24, 0, 0)
            text = "Готов к работе. Подключите OXVA Xlim Pro 2 DNA кабелем Type-C.\n"
        }
        scrollView.addView(logText)

        root.addView(btnConnect)
        root.addView(hexInput)
        root.addView(btnSend)
        root.addView(btnRead)
        root.addView(scrollView)
        setContentView(root)

        usbManager = getSystemService(Context.USB_SERVICE) as UsbManager

        val filter = IntentFilter(ACTION_USB_PERMISSION)
        if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
            registerReceiver(usbReceiver, filter, Context.RECEIVER_NOT_EXPORTED)
        } else {
            registerReceiver(usbReceiver, filter)
        }

        btnConnect.setOnClickListener { findAndConnect() }
        btnSend.setOnClickListener { sendHidPacket() }
        btnRead.setOnClickListener { readHidPacket() }
    }

    private fun findAndConnect() {
        val devices = usbManager.deviceList
        if (devices.isEmpty()) {
            appendLog("Устройства не найдены. Проверьте кабель (нужен data-кабель).")
            return
        }

        for (device in devices.values) {
            appendLog("Найдено: ${device.productName ?: "USB"} (VID: 0x${device.vendorId.toString(16)}, PID: 0x${device.productId.toString(16)})")
            if (usbManager.hasPermission(device)) {
                openHidConnection(device)
            } else {
                val flags = if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.S) PendingIntent.FLAG_MUTABLE else 0
                val pi = PendingIntent.getBroadcast(this, 0, Intent(ACTION_USB_PERMISSION), flags)
                usbManager.requestPermission(device, pi)
            }
        }
    }

    private fun openHidConnection(device: UsbDevice) {
        for (i in 0 until device.interfaceCount) {
            val iface = device.getInterface(i)
            if (iface.interfaceClass == UsbConstants.USB_CLASS_HID) {
                val conn = usbManager.openDevice(device)
                if (conn != null && conn.claimInterface(iface, true)) {
                    connection = conn
                    hidInterface = iface
                    for (e in 0 until iface.endpointCount) {
                        val ep = iface.getEndpoint(e)
                        if (ep.direction == UsbConstants.USB_DIR_IN) endpointIn = ep
                        if (ep.direction == UsbConstants.USB_DIR_OUT) endpointOut = ep
                    }
                    appendLog("[OK] HID-интерфейс #$i захвачен! IN=${endpointIn != null}, OUT=${endpointOut != null}")
                    return
                }
            }
        }
        appendLog("[!] Не удалось захватить HID-интерфейс.")
    }

    private fun sendHidPacket() {
        val conn = connection ?: run {
            appendLog("[!] Сначала подключите устройство.")
            return
        }
        val epOut = endpointOut ?: run {
            appendLog("[!] Нет исходящей конечной точки (OUT).")
            return
        }

        val packet = ByteArray(64)
        val hexBytes = hexInput.text.toString().trim().split("\\s+".toRegex())
        for (i in hexBytes.indices) {
            if (i < 64 && hexBytes[i].isNotEmpty()) {
                packet[i] = hexBytes[i].toIntOrNull(16)?.toByte() ?: 0
            }
        }

        thread {
            val sent = conn.bulkTransfer(epOut, packet, packet.size, 1000)
            runOnUiThread {
                appendLog("Отправлено байт: $sent -> [${packet.take(8).joinToString(" ") { "%02X".format(it) }} ...]")
            }
        }
    }

    private fun readHidPacket() {
        val conn = connection ?: run {
            appendLog("[!] Сначала подключите устройство.")
            return
        }
        val epIn = endpointIn ?: run {
            appendLog("[!] Нет входящей конечной точки (IN).")
            return
        }

        thread {
            val buffer = ByteArray(64)
            val received = conn.bulkTransfer(epIn, buffer, buffer.size, 1500)
            runOnUiThread {
                if (received > 0) {
                    val hexStr = buffer.take(received).joinToString(" ") { "%02X".format(it) }
                    appendLog("Ответ ($received байт): $hexStr")
                } else {
                    appendLog("Нет данных от чипа (код $received).")
                }
            }
        }
    }

    private fun appendLog(msg: String) {
        logText.append("\n$msg")
    }

    override fun onDestroy() {
        super.onDestroy()
        connection?.close()
        unregisterReceiver(usbReceiver)
    }
}
