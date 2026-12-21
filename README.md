<div align="center">

<img src="docs/app-icon.png" width="140" alt="Customizable UI Component Library app icon" />

# Customizable UI Component Library

### Module 1 · Hands-on 1 — Mobile Application Development using Android

[![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=for-the-badge&logo=kotlin&logoColor=white)](https://kotlinlang.org/)
[![Android Studio](https://img.shields.io/badge/Android%20Studio-3DDC84?style=for-the-badge&logo=androidstudio&logoColor=white)](https://developer.android.com/studio)
[![Material 3](https://img.shields.io/badge/Material%203-6750A4?style=for-the-badge&logo=materialdesign&logoColor=white)](https://m3.material.io/)
[![Android 7.0+](https://img.shields.io/badge/Android-7.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://developer.android.com/)

A polished Android showcase of **reusable, customizable UI components** — stylized
gradient buttons and smart validated input fields — designed to be dropped into
any Android project and styled from **XML or Kotlin code**.

</div>

---

## 🎬 Demo

<div align="center">

<img src="docs/demo.gif" width="320" alt="Demo of the Customizable UI Component Library app" />

**▶️ [Watch the full demo video (MP4)](docs/demo.mp4)**

</div>

| Stylized Buttons | Validated Form | Success State |
| :---: | :---: | :---: |
| <img src="docs/screenshots/01-buttons.png" width="240" alt="Stylized buttons screen" /> | <img src="docs/screenshots/02-validated-form.png" width="240" alt="Validated input fields" /> | <img src="docs/screenshots/03-success.png" width="240" alt="Success card after valid submit" /> |

---

## ✨ Highlights

- **Animated gradient header** — colors breathe smoothly between indigo, violet and magenta, with floating glow orbs
- **Staggered entrance** — cards slide up one after another when the screen opens
- **Custom app icon** — glossy pill button + validated input with a glowing tick, adaptive (circle / squircle / rounded-square safe)
- **Press feedback** — every button shrinks slightly with a soft shadow when tapped
- **Live validation** — errors shake, turn red and explain themselves; valid fields turn green
- **Password strength meter** — animated progress bar with Weak / Okay / Strong feedback

## 🎛️ Component 1 — Stylized Buttons

One button, three styles, all drawn programmatically with `GradientDrawable`:

| Style | Look | Interaction |
| --- | --- | --- |
| **Filled** | Indigo → violet gradient, white bold text | Tap to cycle through 4 gradient palettes from Kotlin |
| **Outline** | White with a colored border | Tap to toggle corner radius (rounded ↔ sharp) |
| **Soft** | Light violet tint | Tap for a toast + status update |

## 🧩 Component 2 — Validated Input Fields

Each field carries its own validation rule, error message and success state:

| Field | Rule | Error example |
| --- | --- | --- |
| 👤 Full name | Required, minimum 3 characters | *"Name should have at least 3 characters"* |
| ✉️ Email | Must match Android's email pattern | *"Enter a valid email, e.g. name@example.com"* |
| 📱 Phone | Valid 10-digit Indian mobile number (`+91` optional) | *"Enter a valid 10-digit mobile number"* |
| 🔒 Password | Minimum 6 characters + live strength meter | *"Password must be at least 6 characters"* |

Submitting a fully valid form reveals an animated **success card** with the
entered details — the password is never displayed.

## 🧠 Concepts Demonstrated

| Concept | Where to see it |
| --- | --- |
| Custom view styling from Kotlin | `GradientDrawable` backgrounds in `MainActivity.kt` |
| Property animation | `ValueAnimator`, `ArgbEvaluator`, `ObjectAnimator` |
| XML layouts | `res/layout/activity_main.xml` (ScrollView + cards) |
| Input validation | `validate()` with per-field rules |
| Text watching | `TextWatcher` for live password strength |
| Focus states | Border color changes on focus / error / success |
| Edge-to-edge UI | `enableEdgeToEdge()` + window insets |
| Adaptive launcher icon | `res/mipmap-anydpi-v26/` + Image Asset foreground/background |
| Material 3 theme | `res/values/themes.xml` |

## 🛠️ Tech Stack

| Item | Detail |
| --- | --- |
| Language | Kotlin |
| IDE | Android Studio |
| UI | XML layouts + Material 3 |
| Build system | Gradle (Kotlin DSL) + version catalog |
| Android Gradle Plugin | 9.5.3 |
| Min SDK | 24 (Android 7.0) |
| Target / Compile SDK | 37 |
| Package | `module1.handson1.customizableuicomponentlibrary` |

## 📂 Project Structure

```text
customizable-ui-component-library/
├── app/
│   ├── build.gradle.kts
│   └── src/
│       ├── main/
│       │   ├── AndroidManifest.xml
│       │   ├── java/module1/handson1/customizableuicomponentlibrary/
│       │   │   └── MainActivity.kt        # Styling, animation, validation
│       │   └── res/
│       │       ├── layout/activity_main.xml
│       │       ├── values/                # Strings, colors, themes
│       │       ├── drawable/              # Launcher icon layers
│       │       └── mipmap-*/              # Adaptive launcher icons
│       ├── test/                          # Unit tests
│       └── androidTest/                   # Instrumented tests
├── docs/
│   ├── demo.gif                           # Animated demo (above)
│   ├── demo.mp4                           # Full demo video
│   ├── app-icon.png                       # App icon artwork
│   └── screenshots/                       # App screenshots
├── gradle/                                # Wrapper + version catalog
├── build.gradle.kts
└── settings.gradle.kts
```

## ▶️ How to Run

```bash
git clone https://github.com/Vishalyanamala27/customizable-ui-component-library.git
```

1. Open the cloned folder in **Android Studio**
2. Wait for **Gradle sync** to finish
3. Select an emulator or a connected Android device (Android 7.0 or higher)
4. Press **Run ▶** (`Shift + F10`)

## 🎓 What I Learned

- How reusable UI components keep styling and validation logic in one place
- Drawing gradients, rounded corners and borders in code with `GradientDrawable`
- Animating colors and views with `ValueAnimator` and `ObjectAnimator`
- Giving instant, friendly feedback for form errors instead of silent failures
- Creating an adaptive launcher icon with Image Asset

---

<div align="center">

**Built by [Vishal](https://github.com/Vishalyanamala27)** ·
College Android Project — Module 1, Hands-on 1

⭐ If this project impressed you, consider giving it a star!

</div>
