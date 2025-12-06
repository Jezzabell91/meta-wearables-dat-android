# Starter App Plan: Meta Wearables DAT for Android

A step-by-step guide for web developers to build a minimum viable Android app using the Meta Wearables Device Access Toolkit SDK.

---

## Overview

**Goal:** Build a minimal Android app that connects to Ray-Ban Meta Smart Glasses and streams live camera video to your phone.

**Estimated Learning Curve:** 1-2 weeks for a web developer with no prior Android experience.

**What You'll Build:**
- An app that requests necessary permissions
- Discovers and connects to Meta AI glasses
- Streams live video from the glasses camera
- Captures photos on demand

---

## Phase 1: Environment Setup

### 1.1 Install Required Tools

| Tool | Purpose | Download |
|------|---------|----------|
| Android Studio | IDE for Android development | https://developer.android.com/studio |
| JDK 17+ | Java runtime (bundled with Android Studio) | Included |
| Git | Version control | https://git-scm.com |

### 1.2 Create a GitHub Personal Access Token

The SDK is hosted on GitHub Packages. You need a token to download it:

1. Go to GitHub → Settings → Developer Settings → Personal Access Tokens
2. Create a token with `read:packages` scope
3. Save this token securely (you'll need it in Phase 2)

### 1.3 Register on Meta Wearables Developer Center

1. Visit https://wearables.developer.meta.com
2. Create a developer account
3. Register your organization
4. Create a new project to get your `APPLICATION_ID`

> **Note:** For development/testing, you can use Developer Mode with `APPLICATION_ID = 0`

---

## Phase 2: Project Creation

### 2.1 Create New Android Project

In Android Studio:

1. **File → New → New Project**
2. Select **"Empty Activity"** (with Compose)
3. Configure:
   - Name: `MetaGlassesStarter`
   - Package name: `com.yourname.metaglassesstarter`
   - Language: **Kotlin**
   - Minimum SDK: **API 31 (Android 12.0)**
   - Build configuration: **Kotlin DSL**

### 2.2 Configure Gradle for SDK Access

**File: `settings.gradle.kts`**

Add the Maven repository for the SDK:

```kotlin
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
        maven {
            url = uri("https://maven.pkg.github.com/facebook/meta-wearables-dat-android")
            credentials {
                username = ""  // Not needed
                password = "<YOUR_GITHUB_TOKEN>"  // Your PAT with read:packages
            }
        }
    }
}
```

> **Security Tip:** Store the token in `~/.gradle/gradle.properties` instead of committing it:
> ```properties
> GITHUB_TOKEN=your_token_here
> ```
> Then reference it: `password = providers.gradleProperty("GITHUB_TOKEN").get()`

### 2.3 Add SDK Dependencies

**File: `app/build.gradle.kts`**

```kotlin
plugins {
    alias(libs.plugins.android.application)
    alias(libs.plugins.kotlin.android)
    alias(libs.plugins.kotlin.compose)
}

android {
    namespace = "com.yourname.metaglassesstarter"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.yourname.metaglassesstarter"
        minSdk = 31
        targetSdk = 34
        versionCode = 1
        versionName = "1.0"
    }

    buildFeatures {
        compose = true
    }

    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_1_8
        targetCompatibility = JavaVersion.VERSION_1_8
    }

    kotlinOptions {
        jvmTarget = "1.8"
    }
}

dependencies {
    // Meta Wearables DAT SDK
    implementation("com.meta.wearable:mwdat-core:0.2.1")
    implementation("com.meta.wearable:mwdat-camera:0.2.1")
    implementation("com.meta.wearable:mwdat-mockdevice:0.2.1")  // For testing without hardware

    // Android & Compose
    implementation("androidx.activity:activity-compose:1.10.1")
    implementation(platform("androidx.compose:compose-bom:2024.04.01"))
    implementation("androidx.compose.material3:material3")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.6.2")
    implementation("androidx.lifecycle:lifecycle-viewmodel-compose:2.6.2")
}
```

---

## Phase 3: App Configuration

### 3.1 Configure AndroidManifest

**File: `app/src/main/AndroidManifest.xml`**

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <!-- Required permissions for DAT SDK -->
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="false"
        android:icon="@mipmap/ic_launcher"
        android:label="Meta Glasses Starter"
        android:theme="@style/Theme.Material3.DayNight">

        <!-- Your Application ID from Meta Wearables Developer Center -->
        <!-- Use "0" for Developer Mode during development -->
        <meta-data
            android:name="com.meta.wearable.mwdat.APPLICATION_ID"
            android:value="0" />

        <!-- Optional: Opt out of analytics -->
        <meta-data
            android:name="com.meta.wearable.mwdat.ANALYTICS_OPT_OUT"
            android:value="true" />

        <activity
            android:name=".MainActivity"
            android:exported="true"
            android:screenOrientation="portrait">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

    </application>
</manifest>
```

---

## Phase 4: Core Implementation

This phase builds the minimum viable app with 4 files. Web developers: think of these like React components with hooks.

### 4.1 Project Structure

```
app/src/main/java/com/yourname/metaglassesstarter/
├── MainActivity.kt          # Entry point (like index.js)
├── MainViewModel.kt          # State management (like Redux store)
├── MainScreen.kt             # UI component (like App.jsx)
└── AppState.kt               # State types (like TypeScript interfaces)
```

### 4.2 State Definition

**File: `AppState.kt`**

```kotlin
package com.yourname.metaglassesstarter

import android.graphics.Bitmap
import com.meta.wearable.dat.camera.types.StreamSessionState
import com.meta.wearable.dat.core.types.Device
import com.meta.wearable.dat.core.types.RegistrationState

// Similar to a TypeScript interface defining your app state
data class AppState(
    val registrationState: RegistrationState = RegistrationState.Unknown,
    val devices: List<Device> = emptyList(),
    val isStreaming: Boolean = false,
    val streamState: StreamSessionState = StreamSessionState.STOPPED,
    val currentFrame: Bitmap? = null,
    val error: String? = null
)
```

### 4.3 ViewModel (State Management)

**File: `MainViewModel.kt`**

```kotlin
package com.yourname.metaglassesstarter

import android.app.Application
import android.graphics.Bitmap
import android.graphics.BitmapFactory
import android.graphics.ImageFormat
import android.graphics.Rect
import android.graphics.YuvImage
import androidx.lifecycle.AndroidViewModel
import androidx.lifecycle.viewModelScope
import com.meta.wearable.dat.camera.startStreamSession
import com.meta.wearable.dat.camera.StreamSession
import com.meta.wearable.dat.camera.types.StreamConfiguration
import com.meta.wearable.dat.camera.types.StreamSessionState
import com.meta.wearable.dat.camera.types.VideoFrame
import com.meta.wearable.dat.camera.types.VideoQuality
import com.meta.wearable.dat.core.Wearables
import com.meta.wearable.dat.core.selectors.AutoDeviceSelector
import kotlinx.coroutines.Job
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.flow.update
import kotlinx.coroutines.launch
import java.io.ByteArrayOutputStream

class MainViewModel(application: Application) : AndroidViewModel(application) {

    // State flow - similar to useState in React
    private val _state = MutableStateFlow(AppState())
    val state: StateFlow<AppState> = _state.asStateFlow()

    private var streamSession: StreamSession? = null
    private var videoJob: Job? = null
    private var stateJob: Job? = null

    // Start monitoring SDK state - call after permissions granted
    fun startMonitoring() {
        // Watch registration state changes
        viewModelScope.launch {
            Wearables.registrationState.collect { regState ->
                _state.update { it.copy(registrationState = regState) }
            }
        }

        // Watch for device connections
        viewModelScope.launch {
            Wearables.devices.collect { deviceSet ->
                _state.update { it.copy(devices = deviceSet.toList()) }
            }
        }
    }

    // Register app with Meta AI glasses
    fun register() {
        Wearables.startRegistration(getApplication())
    }

    // Unregister app
    fun unregister() {
        Wearables.startUnregistration(getApplication())
    }

    // Start video streaming from glasses
    fun startStream() {
        val config = StreamConfiguration(
            videoQuality = VideoQuality.MEDIUM,
            frameRate = 24
        )

        streamSession = Wearables.startStreamSession(
            getApplication(),
            AutoDeviceSelector(),  // Auto-selects first available device
            config
        )

        // Collect video frames
        videoJob = viewModelScope.launch {
            streamSession?.videoStream?.collect { frame ->
                handleVideoFrame(frame)
            }
        }

        // Collect stream state
        stateJob = viewModelScope.launch {
            streamSession?.state?.collect { sessionState ->
                _state.update { it.copy(streamState = sessionState) }
            }
        }

        _state.update { it.copy(isStreaming = true) }
    }

    // Stop streaming
    fun stopStream() {
        videoJob?.cancel()
        stateJob?.cancel()
        streamSession?.close()
        streamSession = null
        _state.update {
            it.copy(
                isStreaming = false,
                streamState = StreamSessionState.STOPPED,
                currentFrame = null
            )
        }
    }

    // Capture photo during stream
    fun capturePhoto(onPhoto: (Bitmap) -> Unit) {
        viewModelScope.launch {
            streamSession?.capturePhoto()?.onSuccess { photo ->
                // Handle captured photo
                // For simplicity, we'll use the current frame
                _state.value.currentFrame?.let { onPhoto(it) }
            }
        }
    }

    // Convert video frame to displayable bitmap
    private fun handleVideoFrame(frame: VideoFrame) {
        val buffer = frame.buffer
        val bytes = ByteArray(buffer.remaining())
        val pos = buffer.position()
        buffer.get(bytes)
        buffer.position(pos)

        // Convert I420 to NV21 format
        val nv21 = convertI420toNV21(bytes, frame.width, frame.height)
        val yuvImage = YuvImage(nv21, ImageFormat.NV21, frame.width, frame.height, null)

        val out = ByteArrayOutputStream()
        yuvImage.compressToJpeg(Rect(0, 0, frame.width, frame.height), 50, out)
        val jpegBytes = out.toByteArray()

        val bitmap = BitmapFactory.decodeByteArray(jpegBytes, 0, jpegBytes.size)
        _state.update { it.copy(currentFrame = bitmap) }
    }

    // I420 to NV21 conversion (required for Android)
    private fun convertI420toNV21(input: ByteArray, width: Int, height: Int): ByteArray {
        val output = ByteArray(input.size)
        val ySize = width * height
        val uvSize = ySize / 4

        // Copy Y plane
        input.copyInto(output, 0, 0, ySize)

        // Interleave U and V planes
        for (i in 0 until uvSize) {
            output[ySize + i * 2] = input[ySize + uvSize + i]     // V
            output[ySize + i * 2 + 1] = input[ySize + i]           // U
        }
        return output
    }

    fun setError(message: String?) {
        _state.update { it.copy(error = message) }
    }

    override fun onCleared() {
        super.onCleared()
        stopStream()
    }
}
```

### 4.4 UI Screen

**File: `MainScreen.kt`**

```kotlin
package com.yourname.metaglassesstarter

import androidx.compose.foundation.Image
import androidx.compose.foundation.background
import androidx.compose.foundation.layout.*
import androidx.compose.material3.*
import androidx.compose.runtime.Composable
import androidx.compose.runtime.collectAsState
import androidx.compose.runtime.getValue
import androidx.compose.ui.Alignment
import androidx.compose.ui.Modifier
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.asImageBitmap
import androidx.compose.ui.layout.ContentScale
import androidx.compose.ui.unit.dp
import com.meta.wearable.dat.camera.types.StreamSessionState
import com.meta.wearable.dat.core.types.RegistrationState

@Composable
fun MainScreen(viewModel: MainViewModel) {
    val state by viewModel.state.collectAsState()

    Column(
        modifier = Modifier
            .fillMaxSize()
            .padding(16.dp),
        horizontalAlignment = Alignment.CenterHorizontally
    ) {
        // Title
        Text(
            text = "Meta Glasses Starter",
            style = MaterialTheme.typography.headlineMedium,
            modifier = Modifier.padding(bottom = 24.dp)
        )

        // Error display
        state.error?.let { error ->
            Card(
                colors = CardDefaults.cardColors(containerColor = Color.Red.copy(alpha = 0.1f)),
                modifier = Modifier.fillMaxWidth().padding(bottom = 16.dp)
            ) {
                Text(
                    text = error,
                    color = Color.Red,
                    modifier = Modifier.padding(16.dp)
                )
            }
        }

        // Registration status
        RegistrationSection(
            registrationState = state.registrationState,
            onRegister = { viewModel.register() },
            onUnregister = { viewModel.unregister() }
        )

        Spacer(modifier = Modifier.height(24.dp))

        // Device list
        DeviceSection(devices = state.devices)

        Spacer(modifier = Modifier.height(24.dp))

        // Streaming section
        StreamSection(
            isStreaming = state.isStreaming,
            streamState = state.streamState,
            currentFrame = state.currentFrame,
            hasDevices = state.devices.isNotEmpty(),
            onStartStream = { viewModel.startStream() },
            onStopStream = { viewModel.stopStream() },
            onCapturePhoto = { viewModel.capturePhoto { /* handle photo */ } }
        )
    }
}

@Composable
fun RegistrationSection(
    registrationState: RegistrationState,
    onRegister: () -> Unit,
    onUnregister: () -> Unit
) {
    Card(modifier = Modifier.fillMaxWidth()) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(
                text = "Registration Status",
                style = MaterialTheme.typography.titleMedium
            )

            Text(
                text = when (registrationState) {
                    is RegistrationState.Registered -> "Registered"
                    is RegistrationState.Unregistered -> "Not Registered"
                    is RegistrationState.Unknown -> "Unknown"
                },
                modifier = Modifier.padding(vertical = 8.dp)
            )

            Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                Button(
                    onClick = onRegister,
                    enabled = registrationState !is RegistrationState.Registered
                ) {
                    Text("Register")
                }

                OutlinedButton(
                    onClick = onUnregister,
                    enabled = registrationState is RegistrationState.Registered
                ) {
                    Text("Unregister")
                }
            }
        }
    }
}

@Composable
fun DeviceSection(devices: List<com.meta.wearable.dat.core.types.Device>) {
    Card(modifier = Modifier.fillMaxWidth()) {
        Column(modifier = Modifier.padding(16.dp)) {
            Text(
                text = "Connected Devices (${devices.size})",
                style = MaterialTheme.typography.titleMedium
            )

            if (devices.isEmpty()) {
                Text(
                    text = "No devices connected",
                    color = Color.Gray,
                    modifier = Modifier.padding(vertical = 8.dp)
                )
            } else {
                devices.forEach { device ->
                    Text(
                        text = "• ${device.name}",
                        modifier = Modifier.padding(vertical = 4.dp)
                    )
                }
            }
        }
    }
}

@Composable
fun StreamSection(
    isStreaming: Boolean,
    streamState: StreamSessionState,
    currentFrame: android.graphics.Bitmap?,
    hasDevices: Boolean,
    onStartStream: () -> Unit,
    onStopStream: () -> Unit,
    onCapturePhoto: () -> Unit
) {
    Card(modifier = Modifier.fillMaxWidth()) {
        Column(
            modifier = Modifier.padding(16.dp),
            horizontalAlignment = Alignment.CenterHorizontally
        ) {
            Text(
                text = "Camera Stream",
                style = MaterialTheme.typography.titleMedium
            )

            // Video preview
            Box(
                modifier = Modifier
                    .fillMaxWidth()
                    .height(300.dp)
                    .padding(vertical = 16.dp)
                    .background(Color.Black),
                contentAlignment = Alignment.Center
            ) {
                if (currentFrame != null) {
                    Image(
                        bitmap = currentFrame.asImageBitmap(),
                        contentDescription = "Camera feed",
                        modifier = Modifier.fillMaxSize(),
                        contentScale = ContentScale.Fit
                    )
                } else {
                    Text(
                        text = if (isStreaming) "Connecting..." else "No stream",
                        color = Color.White
                    )
                }
            }

            // Stream status
            Text(
                text = "Status: $streamState",
                modifier = Modifier.padding(bottom = 16.dp)
            )

            // Controls
            Row(horizontalArrangement = Arrangement.spacedBy(8.dp)) {
                if (!isStreaming) {
                    Button(
                        onClick = onStartStream,
                        enabled = hasDevices
                    ) {
                        Text("Start Stream")
                    }
                } else {
                    Button(
                        onClick = onCapturePhoto,
                        enabled = streamState == StreamSessionState.STREAMING
                    ) {
                        Text("Capture")
                    }

                    OutlinedButton(onClick = onStopStream) {
                        Text("Stop")
                    }
                }
            }
        }
    }
}
```

### 4.5 Main Activity

**File: `MainActivity.kt`**

```kotlin
package com.yourname.metaglassesstarter

import android.Manifest
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.compose.setContent
import androidx.activity.result.contract.ActivityResultContracts
import androidx.activity.viewModels
import androidx.compose.material3.MaterialTheme
import androidx.compose.material3.Surface
import com.meta.wearable.dat.core.Wearables

class MainActivity : ComponentActivity() {

    private val viewModel: MainViewModel by viewModels()

    // Required permissions for DAT SDK
    private val requiredPermissions = arrayOf(
        Manifest.permission.BLUETOOTH,
        Manifest.permission.BLUETOOTH_CONNECT,
        Manifest.permission.INTERNET
    )

    // Permission request launcher
    private val permissionLauncher = registerForActivityResult(
        ActivityResultContracts.RequestMultiplePermissions()
    ) { permissions ->
        val allGranted = permissions.entries.all { it.value }
        if (allGranted) {
            initializeSDK()
        } else {
            viewModel.setError("Please grant all permissions (Bluetooth, Internet)")
        }
    }

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        // Request permissions first
        permissionLauncher.launch(requiredPermissions)

        // Set up UI
        setContent {
            MaterialTheme {
                Surface {
                    MainScreen(viewModel)
                }
            }
        }
    }

    private fun initializeSDK() {
        // Initialize the DAT SDK - REQUIRED before using any Wearables APIs
        Wearables.initialize(this)

        // Start monitoring device and registration state
        viewModel.startMonitoring()
    }
}
```

---

## Phase 5: Testing

### 5.1 Testing Without Hardware (MockDeviceKit)

You can test your app without physical glasses using MockDeviceKit:

```kotlin
// In your ViewModel or test setup
val mockDeviceKit = MockDeviceKit.getInstance(context)
mockDeviceKit.createMockDevice()  // Creates a simulated device
```

### 5.2 Testing With Real Hardware

1. Enable **Developer Mode** on your Ray-Ban Meta glasses
2. Pair glasses with your Android device via Bluetooth
3. Install and run your app
4. Grant all permissions when prompted
5. Tap "Register" to connect with the Meta AI app
6. Once registered, your glasses should appear in the device list
7. Tap "Start Stream" to begin video streaming

---

## Phase 6: Extension Points

Once your starter app is working, here are ways to extend it:

### 6.1 Add Photo Sharing

```kotlin
// Share captured photos using Android's share intent
fun sharePhoto(bitmap: Bitmap) {
    val file = File(cacheDir, "shared_image.png")
    FileOutputStream(file).use {
        bitmap.compress(Bitmap.CompressFormat.PNG, 90, it)
    }

    val uri = FileProvider.getUriForFile(context, "${packageName}.fileprovider", file)
    val intent = Intent(Intent.ACTION_SEND).apply {
        type = "image/png"
        putExtra(Intent.EXTRA_STREAM, uri)
        addFlags(Intent.FLAG_GRANT_READ_URI_PERMISSION)
    }
    startActivity(Intent.createChooser(intent, "Share"))
}
```

### 6.2 Add AI/ML Processing

```kotlin
// Process frames with ML Kit, TensorFlow Lite, etc.
private fun handleVideoFrame(frame: VideoFrame) {
    val bitmap = frameToBitmap(frame)

    // Example: Object detection
    val detector = ObjectDetection.getClient(options)
    detector.process(InputImage.fromBitmap(bitmap, 0))
        .addOnSuccessListener { objects ->
            // Handle detected objects
        }
}
```

### 6.3 Add Video Recording

```kotlin
// Save stream to file using MediaRecorder or similar
class VideoRecorder {
    fun startRecording(outputFile: File) { /* ... */ }
    fun stopRecording() { /* ... */ }
    fun addFrame(bitmap: Bitmap) { /* ... */ }
}
```

### 6.4 Add Navigation

For multi-screen apps, add Jetpack Navigation:

```kotlin
dependencies {
    implementation("androidx.navigation:navigation-compose:2.7.7")
}
```

---

## Quick Reference: Web → Android Concepts

| Web Concept | Android/Kotlin Equivalent |
|-------------|---------------------------|
| `npm install` | Add to `build.gradle.kts` dependencies |
| `package.json` | `build.gradle.kts` |
| React Component | `@Composable` function |
| `useState` | `MutableStateFlow` + `collectAsState()` |
| `useEffect` | `LaunchedEffect` or ViewModel `init` |
| Redux Store | `ViewModel` with `StateFlow` |
| Props | Function parameters |
| Event handlers | Lambda parameters `onClick = { }` |
| CSS-in-JS | `Modifier` chains |
| `fetch()` | Kotlin Coroutines + Retrofit/Ktor |
| TypeScript interface | Kotlin `data class` |
| `async/await` | `suspend fun` + coroutines |
| Observable/RxJS | Kotlin `Flow` |

---

## Troubleshooting

| Issue | Solution |
|-------|----------|
| "Cannot resolve mwdat-core" | Check GitHub token in settings.gradle.kts |
| "Permission denied" | Ensure all permissions granted in device settings |
| "No devices found" | Check Bluetooth is enabled and glasses are paired |
| "Registration failed" | Ensure Meta AI app is installed and logged in |
| Build errors | Run `File → Sync Project with Gradle Files` |
| Emulator issues | Use a physical device (SDK requires Bluetooth) |

---

## Resources

- [Meta Wearables Developer Center](https://wearables.developer.meta.com)
- [API Reference](https://wearables.developer.meta.com/docs/reference/android/dat/0.2)
- [Developer Documentation](https://wearables.developer.meta.com/docs/develop/)
- [GitHub Discussions](https://github.com/facebook/meta-wearables-dat-android/discussions)
- [Sample App Source](./samples/CameraAccess/) - Reference implementation in this repo

---

## Next Steps

1. Complete Phases 1-4 to get your starter app running
2. Test with MockDeviceKit first
3. Once working, test with real glasses
4. Extend with features from Phase 6
5. Explore the full CameraAccess sample app for advanced patterns

Good luck building your first Meta Glasses app!
