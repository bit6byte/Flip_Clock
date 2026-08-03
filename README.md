# <p align="center">⏰ Flip Clock</p>

<p align="center">
  <strong>A beautifully crafted Android flip clock with smooth animations, real-time battery monitoring, and deep customization.</strong>
</p>

<p align="center">
  <a href="https://flutter.dev"><img src="https://img.shields.io/badge/Flutter-3.12%2B-02569B?style=for-the-badge&logo=flutter&logoColor=white" alt="Flutter"></a>
  <a href="https://developer.android.com"><img src="https://img.shields.io/badge/Android-5.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Android"></a>
  <a href="https://github.com/bit6byte/Flip_Clock/releases"><img src="https://img.shields.io/badge/Version-1.0.0-6366F1?style=for-the-badge" alt="Version"></a>
</p>

<p align="center">
  <a href="#about">About</a> •
  <a href="#features">Features</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#tech-stack">Tech Stack</a> •
  <a href="#design">Design</a> •
  <a href="#config">Config</a> •
  <a href="#usage">Usage</a> •
  <a href="#developer">Developer</a>
</p>

---

## 📌 About the App

**Flip Clock** is a beautifully designed Android application that displays time in an elegant flip clock format. Built with Flutter, it features smooth 60fps animations, real-time battery monitoring, and various customization options to enhance your desktop or bedside viewing experience.

* 🎨 **Customizable:** Dynamic Themes & Flexible Display Options
* 🔋 **Battery Monitor:** Real-time Level & Status Tracking
* ⚡ **Performant:** Ultra-smooth 60fps Card Flip Animations

---

## ✨ Features

### ⏱️ Flip Clock Engine
* **12-Hour Format:** Time displayed with clear AM/PM indicators.
* **Real-time Seconds:** Live seconds counter with realistic mechanical flip transitions.
* **Date Display:** Full date shown in `DD/MM/YYYY` format alongside the current day of the week.
* **Split Line Effect:** Authentic center-split card design on every digit.
* **Custom Typography:** Integrated `TitanOne` display font for a bold, retro clock aesthetic.

### 🔋 Battery Intelligence
* **Real-Time Level:** Live battery percentage updated continuously.
* **Dynamic Icons:** 6 distinct battery states that automatically change based on charge level.
* **Status Indicators:**
  * 🟢 **Green:** Charging active
  * 🔴 **Red:** Low battery ($\le 20\%$)
  * ⚪ **Gray:** Normal discharge mode

### 📺 Display & Interaction Controls
* **Sticky Fullscreen:** Immersive borderless presentation.
* **Orientation Locking:** Quick toggles for portrait and landscape modes.
* **Keep Screen On:** Prevents system sleep mode while active.
* **Tap Gestures:** Tap clock elements to toggle fullscreen controls instantly.

### ⚙️ Settings & Info
* Displays App Name, Version, Build Number, and Developer Metadata.
* Quick links to official Privacy Policy and Project Repositories.

---

## 📱 Screenshots

| Main Clock Screen | Fullscreen Mode | Battery Details | Settings View |
| :---: | :---: | :---: | :---: |
| *(Add Image Link)* | *(Add Image Link)* | *(Add Image Link)* | *(Add Image Link)* |

---

## 🛠️ Tech Stack & Dependencies

* **Framework:** [Flutter](https://flutter.dev) (Dart)
* **Design & Typography:** TitanOne Custom Font
* **Icons:** Lucide / Material Icons

```yaml
# pubspec.yaml dependencies snippet
dependencies:
  flutter:
    sdk: flutter
  cupertino_icons: ^1.0.8
  battery_plus: ^6.2.1
  wakelock_plus: ^1.2.1
  flutter_svg: ^2.0.10+1
