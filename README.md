# DualCam

An iOS-inspired native Android camera app built with **Kotlin**, **Jetpack Compose**, and **CameraX `ConcurrentCamera`** that captures simultaneous **front + back** photos and videos with live composited layouts.

## Features
- **Concurrent Front + Back Capture**: Inspects `ProcessCameraProvider.availableConcurrentCameraInfos` at launch and binds both cameras via `ConcurrentCamera.SingleCameraConfig`.
- **Graceful Single-Camera Fallback**: On devices/emulators without concurrent camera HAL support, displays a friendly iOS-style alert and falls back to single-camera mode with a front/back flip button.
- **Photo Mode**: One shutter tap captures both cameras simultaneously and saves **3 outputs** to `Pictures/DualCam`:
  - `DualCam_MIX_<timestamp>.jpg` (composited in the active layout)
  - `DualCam_BACK_<timestamp>.jpg`
  - `DualCam_FRONT_<timestamp>.jpg`
- **Video Mode & Dual Mode**: Synchronized recording from both cameras (mic audio recorded on the primary stream only) saved to `Movies/DualCam`, followed by an off-thread OpenGL ES 2.0 + `MediaCodec` + `MediaMuxer` composition pass (`DualCam_MIX_<timestamp>.mp4`) with live progress indicator.
- **3 Switchable Layouts**:
  - **Picture-in-Picture (PiP)**: Draggable, corner-snapping rounded window; tap the PiP window to swap main/secondary cameras.
  - **Split Vertical**: Top / bottom dual view.
  - **Split Horizontal**: Side-by-side dual view.
- **iOS Camera Controls**: Translucent frosted-glass top pills (`Flash/Torch`, `Timer 3s/10s`, `Layout`, `Settings`), yellow tap-to-focus reticle, pinch-to-zoom + zoom presets, rule-of-thirds grid, `4:3` / `16:9` aspect ratio, `1080p` / `720p` quality, scrolling `"PHOTO · VIDEO · DUAL"` wheel with haptics, morphing shutter button, capture flash & thumbnail pulse, and an in-app photo/video gallery viewer.

## Tech Stack
- **Language / UI**: Kotlin 2.0.21, Jetpack Compose (BOM `2024.12.01`, Material3 dark base + custom iOS theme)
- **Camera**: CameraX `1.4.1` (`camera-core`, `camera-camera2`, `camera-lifecycle`, `camera-video`, `camera-view`)
- **Video Composition**: Android `MediaCodec`, `EGL14`, OpenGL ES 2.0 (`GLES20` + `OES_EGL_image_external` SDF rounded-corner shader), `MediaExtractor`, `MediaMuxer`
- **Storage**: Scoped `MediaStore` (`Pictures/DualCam`, `Movies/DualCam`)
- **SDK**: `minSdk 30` (Android 11), `targetSdk 35`

## Setup & Build
1. Open the project in Android Studio (Ladybug+ / JDK 17) or use the Gradle wrapper from the project root.
2. Ensure `local.properties` points to your Android SDK (`sdk.dir=...`).
3. Build the debug APK:
   ```bash
   ./gradlew assembleDebug
   ```
   APK output:
   `app/build/outputs/apk/debug/app-debug.apk`
4. Run unit tests:
   ```bash
   ./gradlew testDebugUnitTest
   ```

## Supported Devices & Limitations
- **Concurrent Camera Hardware**: Requires Android 11+ (API 30+) **and** Camera2 concurrent streaming support (`PackageManager.FEATURE_CAMERA_CONCURRENT` / non-empty front+back pair in `availableConcurrentCameraInfos`), such as Pixel 6/7/8/9 series, Samsung Galaxy S21–S25 / Z Fold / Z Flip series, and modern Snapdragon 8/7-series devices.
- **Emulators**: Standard Android Studio emulators do **not** expose concurrent front+back camera streams; DualCam will automatically display the "Single Camera Mode" iOS alert and run in single-camera mode.
- **Safe Defaults & Hardware Stream Limits**:
  - Simultaneous 4K recording across two hardware pipelines exceeds thermal/ISP bandwidth on most devices, so DualCam defaults to **1080p** (`Quality.FHD`) with automatic **720p** (`Quality.HD`) fallback if the HAL rejects dual 1080p streams.
  - DualCam first attempts binding `Preview + ImageCapture + VideoCapture` on both cameras; on devices whose Camera2 concurrent HAL caps each camera at 2 streams, it automatically scopes concurrent binding to `Preview + ImageCapture` (Photo) or `Preview + VideoCapture` (Video/Dual) while using `PreviewView` frame snapshots for secondary snaps in Dual mode.
  - **Blur**: Uses hardware `RenderEffect` blur (`Modifier.iosBackdropBlur`) on Android 12+ (API 31+) and a clean translucent dark surface fallback on Android 11 (API 30).
  - **Viewfinder**: Uses `PreviewView.ImplementationMode.COMPATIBLE` (`TextureView`) so `12dp` rounded viewfinder corners and the draggable rounded PiP window clip cleanly without `SurfaceView` z-order bleed.

## Real-Device Test Checklist
1. **Permissions**: Fresh install -> verify the iOS-style `DualCam Access` screen appears -> tap **Allow Access** -> grant Camera & Microphone.
2. **Concurrent Detection**: On a supported phone, confirm both front and back feeds appear live (with `"DUAL · BACK MAIN"` badge); on an unsupported device, verify the friendly `"Single Camera Mode"` alert appears without crashing and the flip button switches front/back.
3. **Layouts & PiP Gestures**:
   - Cycle layouts (`PiP` -> `Split V` -> `Split H`) from the top pill.
   - Drag the PiP window toward each corner and release -> confirm spring corner snapping.
   - Tap the PiP window -> confirm main and secondary cameras swap roles.
4. **Photo Mode**:
   - Tap shutter in `PHOTO` mode -> verify white capture flash, thumbnail pulse, and 3 saved files (`_MIX_`, `_BACK_`, `_FRONT_`) in `Pictures/DualCam` via the bottom-left gallery viewer.
5. **Focus, Zoom, Flash, Timer, Grid**:
   - Tap anywhere on viewfinder -> verify yellow focus square animation.
   - Pinch to zoom and tap `1x` / `2x` pills -> confirm smooth zoom.
   - Toggle `3s` timer -> tap shutter -> verify `3, 2, 1` countdown before capture.
   - Open Settings sheet -> toggle `4:3` / `16:9`, `1080p` / `720p`, and `Rule of Thirds Grid`.
6. **Video & Dual Modes**:
   - Switch to `VIDEO` -> tap red shutter (morphs to rounded square) -> verify red timer pill pulses at top.
   - Stop recording -> verify `"Compositing Dual Video · XX%"` progress indicator -> open Gallery viewer and play `_MIX_` video with audio and verify `_BACK_` & `_FRONT_` clips exist in `Movies/DualCam`.
   - Test `DUAL` mode: start recording and tap the adjacent white snapshot button mid-recording.
7. **Lifecycle & Edge Cases**:
   - Press Home/switch apps while recording -> confirm recording stops and finalizes cleanly without crashing.
   - Rotate device to landscape -> verify side-rail controls and aspect ratio remain usable.
