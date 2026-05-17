# Shilpa-Kala 🏺
### Digital Portfolio Assistant for Karnataka Artisans

[![Min SDK](https://img.shields.io/badge/minSdk-24-brightgreen)](https://developer.android.com/about/versions/nougat)
[![Target SDK](https://img.shields.io/badge/targetSdk-34-blue)](https://developer.android.com/about/versions/14)
[![Language](https://img.shields.io/badge/language-Kotlin-orange)](https://kotlinlang.org/)
[![Architecture](https://img.shields.io/badge/architecture-MVVM-purple)](https://developer.android.com/topic/architecture)

---

## 📖 Problem Statement

Wood carvers and "Gombe" makers in places like **Channapatna** and **Kinnala** have exceptional skills
but struggle with product photography. Their WhatsApp photos appear dull, making their high-quality
handcrafted work look cheap to city buyers — costing them sales and fair pricing.

---

## 🎯 Vision

**Shilpa-Kala** is a Digital Portfolio Assistant that helps artisans *professionalize* their product
photos. The app adds:
- Guided camera overlays for perfect framing
- Automatic "Handmade in Karnataka" branding
- Heritage-styled price tags and artisan labels
- One-tap sharing to WhatsApp, Facebook, Instagram

---

## ✨ Features

| Feature | Description |
|---------|-------------|
| 📷 Guided Camera | CameraX with corner guides, rule-of-thirds grid, flash support |
| 🏺 Brand Overlay | Auto-applies artisan name, product type, heritage label, price tag |
| 🖼️ Gallery | Grid view of all branded photos with share & delete |
| 📤 Share | One-tap share to WhatsApp, Facebook, Instagram via Android intent |
| 💾 Offline Storage | All data stored locally — no internet needed |
| ⚙️ Settings | Save your name and default product type for quick reuse |

---

## 🏗️ Architecture

```
com.shilpakala/
├── activities/
│   ├── SplashActivity.kt        # Animated splash with Karnataka branding
│   ├── MainActivity.kt          # Nav host with bottom navigation
│   └── BrandingActivity.kt      # Photo editing + overlay application
├── camera/
│   ├── CameraFragment.kt        # CameraX preview, capture, flash, flip
│   └── CameraGuideView.kt       # Custom canvas overlay with corner guides
├── ui/
│   ├── HomeFragment.kt          # Dashboard with quick actions
│   ├── GalleryFragment.kt       # Product grid with share/delete
│   ├── SettingsFragment.kt      # Artisan profile settings
│   └── ShareUtils.kt            # Share intent builder
├── adapters/
│   └── ProductAdapter.kt        # ListAdapter for gallery RecyclerView
├── models/
│   ├── ProductModel.kt          # Product data class
│   └── ArtisanModel.kt          # Artisan profile data class
├── imageprocessing/
│   └── ImageBrandingProcessor.kt # Bitmap overlay engine
├── storage/
│   └── PhotoStorage.kt          # File I/O + JSON metadata
├── repository/
│   └── ProductRepository.kt     # Data access abstraction
├── viewmodel/
│   ├── HomeViewModel.kt
│   └── GalleryViewModel.kt
└── utils/
    ├── BitmapUtils.kt
    ├── PermissionUtils.kt
    └── ExtensionFunctions.kt
```

---

## 🎨 Design System

| Token | Value | Usage |
|-------|-------|-------|
| `karnataka_red` | `#C62828` | Primary actions, headers, branding |
| `karnataka_gold` | `#FDD835` | Accents, price badges, guide frame |
| `off_white` | `#FFF8E1` | App background |
| `black` | `#212121` | Body text |

---

## 🚀 Setup Instructions

### Prerequisites
- Android Studio Hedgehog (2023.1.1) or later
- JDK 8+
- Android device / emulator with API 24+

### Steps

1. **Clone / Extract** the project:
   ```bash
   unzip ShilpaKala.zip -d ShilpaKala
   ```

2. **Open in Android Studio**:
   - File → Open → select the `ShilpaKala` folder
   - Wait for Gradle sync to complete

3. **Add Poppins fonts** *(optional but recommended)*:
   - Download from [Google Fonts](https://fonts.google.com/specimen/Poppins)
   - Place `Poppins-Regular.ttf`, `Poppins-SemiBold.ttf`, `Poppins-Bold.ttf`
     into `app/src/main/res/font/`

4. **Run**:
   - Connect a physical device (recommended for camera)
   - Click ▶ Run or press `Shift+F10`

---

## 📱 Permissions

| Permission | Purpose |
|-----------|---------|
| `CAMERA` | Capture product photos |
| `READ_MEDIA_IMAGES` (API 33+) | Access saved photos |
| `READ/WRITE_EXTERNAL_STORAGE` (API ≤ 29) | Save branded images |

All permissions are requested at runtime with clear explanations.

---

## 🧪 Testing Checklist

### Camera
- [ ] Camera preview loads on Camera tab
- [ ] Capture button takes a photo and opens Branding screen
- [ ] Flash toggle cycles Off → On → Auto
- [ ] Front/back camera switch works
- [ ] Permission denial shows helpful message + Grant button

### Branding
- [ ] Captured image shows in preview
- [ ] Entering artisan name updates overlay preview live
- [ ] Price field updates price badge live
- [ ] "Apply Branding" adds professional overlay to the image
- [ ] "Save Photo" saves to app storage
- [ ] "Share Photo" opens Android share sheet

### Gallery
- [ ] Saved photos appear in 2-column grid
- [ ] Photo count badge updates correctly
- [ ] Share button opens share chooser
- [ ] Delete shows confirmation dialog
- [ ] Empty state shown when no photos exist

### Settings
- [ ] Artisan name saved to SharedPreferences
- [ ] Saved name auto-fills in Branding screen
- [ ] Preview updates live as name is typed

### General
- [ ] Splash animation plays correctly
- [ ] Bottom navigation switches tabs
- [ ] App works fully offline (no crash without internet)
- [ ] No crash when rotating device

---

## 🚢 Deployment Guide

### Debug APK
```bash
./gradlew assembleDebug
# Output: app/build/outputs/apk/debug/app-debug.apk
```

### Release APK (requires signing)
1. Generate a keystore:
   ```bash
   keytool -genkey -v -keystore shilpakala.jks -alias shilpakala \
     -keyalg RSA -keysize 2048 -validity 10000
   ```
2. Add signing config to `app/build.gradle`
3. Build:
   ```bash
   ./gradlew assembleRelease
   ```

### Play Store
- Min SDK 24 covers ~95% of active Android devices
- Target SDK 34 is required for Play Store submissions as of 2024
- APK size estimate: ~6–8 MB

---

## 🌟 Impact Goals

- **Brand India**: Enhance the perceived value of Indian handicrafts globally
- **Digital Literacy**: Teach artisans the power of visual branding
- **Economic Empowerment**: Help artisans charge premium prices for quality work

---

## 📄 License

Built for educational purposes under the **Shilpa-Kala** project (Project #10).
© 2024 — Made with ❤️ for Karnataka Artisans
