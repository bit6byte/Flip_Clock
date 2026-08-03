# Flip Clock ⏰

<div align="center">

![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)
![Android](https://img.shields.io/badge/Android-3DDC84?style=for-the-badge&logo=android&logoColor=white)
![License](https://img.shields.io/badge/License-All%20Rights%20Reserved-red?style=for-the-badge)

**A beautiful, feature-rich flip clock app with customizable settings and battery monitoring**

[Features](#-features) • [Installation](#-installation) • [Usage](#-usage) • [Screenshots](#-screenshots) • [Tech Stack](#-tech-stack) • [Contributing](#-contributing)

</div>

---

## 📱 About

**Flip Clock** is a beautifully designed Android application that displays time in an elegant flip clock format. Built with Flutter, it features smooth animations, real-time battery monitoring, and various customization options to enhance your experience.

### Key Highlights
- 🎨 Beautiful flip clock animations with realistic card flips
- 🔋 Real-time battery monitoring with animated indicators
- 🎯 Customizable display settings (fullscreen, landscape mode)
- 📱 Responsive design that adapts to all screen sizes
- ⚡ Keep screen on functionality
- 🎨 Custom fonts and dark theme

---

## ✨ Features

### 🕐 Flip Clock Display
- **12-hour format** with AM/PM indicator
- **Real-time seconds** display
- **Date display** in DD/MM/YYYY format
- **Day of week** shown in full
- **Smooth flip animations** with realistic card transitions
- **Split line effect** for authentic flip clock look

### 🔋 Battery Monitoring
- **Real-time battery level** percentage display
- **Dynamic battery icons** (6 different states based on level)
- **Color-coded status:**
  - 🟢 Green: Charging
  - 🔴 Red: Low battery (≤20%)
  - ⚪ Gray: Normal
- **Animated transitions** between battery states
- **Battery state detection** (charging, discharging, full)

### 🎛️ Display Controls
- **Full Screen Mode:** Immersive sticky fullscreen experience
- **Landscape Mode:** Toggle between portrait and landscape orientations
- **Keep Screen On:** Prevent screen from turning off
- **Tap to Toggle:** Tap clock widgets to enter/exit fullscreen

### ⚙️ Settings Screen
- **App Information:**
  - App name, version, and build number
- **Developer Information:**
  - Developer profile and contact details
  - Privacy policy access
- **Display Settings:**
  - Full screen mode status
  - Landscape mode status
- **Battery Settings:**
  - Battery indicator visibility toggle
  - Current battery level display
- **Screen Settings:**
  - Keep screen on status

### 🎯 Navigation Controls
Easy-to-use bottom navigation with tooltips:
- **Fullscreen Toggle:** Enter/exit fullscreen mode
- **Rotate Screen:** Toggle landscape orientation
- **Battery Toggle:** Show/hide battery indicator
- **Keep Screen On:** Toggle wakelock functionality
- **Settings:** Navigate to settings screen

---

## 📸 Screenshots

<div align="center">

### Portrait Mode
*Beautiful flip clock display with battery indicator in portrait orientation*

<p align="center">
  <img src="vertical.PNG" width="300" alt="Portrait Mode 1" />
  <img src="vertical_1.PNG" width="300" alt="Portrait Mode 2" />
</p>

---

### Landscape Mode
*Wide view with battery badge positioned at the top*

<p align="center">
  <img src="horizontal.PNG" width="650" alt="Landscape Mode" />
</p>

---

### Settings Screen
*Comprehensive settings with app and developer information*

<p align="center">
  <img src="settings.PNG" width="300" alt="Settings Screen" />
</p>

</div>

---

## 🛠️ Tech Stack

### Core Technologies
- **Framework:** Flutter (SDK ^3.12.2)
- **Language:** Dart
- **Platform:** Android (API 21+)

### Key Dependencies

#### UI & Animation
- **[flip_board](https://pub.dev/packages/flip_board)** (^1.0.0) - Flip clock animation widget
- **[animated_digit](https://pub.dev/packages/animated_digit)** (^3.0.0) - Animated digit transitions
- **[flutter_screenutil](https://pub.dev/packages/flutter_screenutil)** (^5.9.3) - Responsive UI scaling

#### State Management
- **[provider](https://pub.dev/packages/provider)** (^6.1.5+1) - State management solution

#### Device Features
- **[battery_plus](https://pub.dev/packages/battery_plus)** (^7.1.1) - Battery level and state monitoring
- **[wakelock_plus](https://pub.dev/packages/wakelock_plus)** (^1.2.0) - Keep screen on functionality
- **[url_launcher](https://pub.dev/packages/url_launcher)** (^6.3.1) - Launch URLs and email clients

#### Utilities
- **[intl](https://pub.dev/packages/intl)** (^0.20.3) - Internationalization and date formatting

### Dev Dependencies
- **flutter_test** - Testing framework
- **flutter_lints** (^6.0.0) - Code linting
- **flutter_launcher_icons** (^0.13.1) - App icon generation
- **change_app_package_name** (^1.5.0) - Package name changer

---

## 📂 Project Structure

```
lib/
├── main.dart                          # App entry point
├── core/
│   └── theme/
│       ├── app_theme.dart             # Colors and text styles
│       └── app_sizes.dart             # Responsive sizing utilities
└── features/
    ├── home/
    │   ├── providers/
    │   │   └── mainProvider.dart      # State management
    │   ├── screens/
    │   │   └── screen.dart            # Home screen
    │   └── widgets/
    │       ├── battery_badge.dart     # Battery indicator widget
    │       ├── hours_clock_widget.dart # Hours display widget
    │       ├── minutes_clock_widget.dart # Minutes display widget
    │       └── tool_tips.dart          # Bottom navigation controls
    └── settings/
        ├── screens/
        │   └── settings_screen.dart   # Settings page
        └── widgets/
            └── settings_tile.dart     # Settings tile component
```

### Architecture Pattern
- **Pattern:** Feature-based architecture with Provider state management
- **State Management:** Provider (ChangeNotifier)
- **Navigation:** Navigator 1.0 with custom page transitions

---

## 🚀 Installation

### Prerequisites
- Flutter SDK (^3.12.2)
- Dart SDK
- Android Studio / VS Code with Flutter extensions
- Android device or emulator (API 21+)

### Steps

1. **Clone the repository**
   ```bash
   git clone https://github.com/bitbyte-dev/Flip_Clock.git
   cd Flip_Clock
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run the app**
   ```bash
   # Debug mode
   flutter run
   
   # Or run on specific device
   flutter run -d <device-id>
   ```

### Build APK

```bash
# Debug build
flutter build apk --debug

# Release build
flutter build apk --release

# App bundle for Google Play
flutter build appbundle --release
```

---

## 📱 Usage

### Basic Controls
- **Tap on clock widgets** to toggle fullscreen mode
- **Use bottom navigation buttons** to control various settings
- **Navigate to settings** for more options and information

### Settings
1. Tap the **Settings** button (gear icon) in bottom navigation
2. View app information and developer details
3. Toggle display options (fullscreen, landscape, battery indicator)
4. Access privacy policy and contact developer

### Display Modes
- **Portrait Mode:** Default orientation with battery badge at bottom
- **Landscape Mode:** Wide view with battery badge at top
- **Fullscreen Mode:** Immersive experience without navigation bar

---

## 🎨 Design System

### Color Palette
```dart
Background:      #000000 (Pure Black)
Sub Background:  #111111 (Dark Gray)
Text:            #FFFFFF (White)
Sub Text:        #9D9D9D (Gray)
Border:          #3A3A3C (Dark Gray)
```

### Typography
- **Primary Font:** TitanOne (Custom display font)
- **Time Display:** 210.sp (responsive)
- **Secondary Text:** 22.sp
- **Icon Size:** 20.sp

### Responsive Design
- **Base Design Size:** 360x690
- **Framework:** flutter_screenutil for responsive scaling
- **Orientation:** Portrait mode (configurable)
- **Split Screen:** Supported

---

## 🔧 Configuration

### Android Configuration
- **Package Name:** `com.bit6byte.flip_clock`
- **Min SDK:** 21 (Android 5.0)
- **Target SDK:** Latest Flutter SDK
- **Java Version:** 17
- **Kotlin JVM Target:** 17

### Permissions
- **Battery Stats:** Read battery level and state
- **Wake Lock:** Keep screen on
- **System UI:** Fullscreen and immersive mode

---

## 🤝 Contributing

Contributions are welcome! Here's how you can help:

1. **Fork the repository**
2. **Create a feature branch**
   ```bash
   git checkout -b feature/AmazingFeature
   ```
3. **Commit your changes**
   ```bash
   git commit -m 'Add some AmazingFeature'
   ```
4. **Push to the branch**
   ```bash
   git push origin feature/AmazingFeature
   ```
5. **Open a Pull Request**

### Development Guidelines
- Follow Flutter/Dart best practices
- Maintain feature-based architecture
- Write clean, documented code
- Test on multiple devices

---

## 📝 License

This project is proprietary software. All rights reserved.

**Copyright © 2026 Bit6Byte. All rights reserved.**

---

## 👨‍💻 Developer

<div align="center">

**Ahmed Khan**  
*Computer Science Student & Developer*

**Specialization:** Full-stack web development  
**Education:** Diploma in Software Engineering at Aptech

### Connect with me

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/ahmedkhan-dev99)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/bitbyte-dev)
[![Email](https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white)](mailto:bit6byte@gmail.com)

</div>

---

## 📞 Support

For questions, bug reports, or feature requests:

- **Email:** bit6byte@gmail.com
- **Subject:** Flip Clock App Support
- **GitHub Issues:** [Create an issue](https://github.com/bitbyte-dev/Flip_Clock/issues)

---

## 🙏 Acknowledgments

- [Flutter](https://flutter.dev/) - Amazing cross-platform framework
- [flip_board](https://pub.dev/packages/flip_board) - Flip clock animation widget
- All contributors and supporters

---



---

<div align="center">

**Made with ❤️ by [Bit6Byte](https://github.com/bitbyte-dev)**

*Last Updated: 2026 | Version: 1.0.0*

</div>
