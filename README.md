
# 💱 Currency Converter – Offline Currency Conversion App

<p align="center">
  <h1 align="center">Currency Converter</h1>
  <p align="center">
    A Simple Offline Currency Conversion Mobile Application
  </p>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Flutter-Framework-blue?logo=flutter"/>
  <img src="https://img.shields.io/badge/Dart-Programming%20Language-blue?logo=dart"/>
  <img src="https://img.shields.io/badge/Mode-Offline-orange"/>
  <img src="https://img.shields.io/badge/Platform-Android-green?logo=android"/>
</p>

---

## 📌 Project Overview

The Currency Converter is a mobile application developed using Flutter and Dart to perform currency conversions through a simple and user-friendly interface.

The application allows users to enter an amount, select currencies, and calculate the converted value using predefined exchange rates.

This project focuses on implementing currency conversion logic, user input handling, and a clean mobile user interface.

---

## 🎯 Project Objectives

- Simplify currency conversion.
- Provide a user-friendly mobile interface.
- Perform currency calculations efficiently.
- Support offline currency conversion.
- Demonstrate Flutter and Dart programming skills.
- Improve understanding of application logic and user input handling.

---

## ✨ Key Features

### 💱 Currency Conversion

- Enter the amount to convert.
- Select the source currency.
- Select the target currency.
- Calculate the converted amount.
- Display the conversion result.

### 📱 Offline Functionality

- Perform conversions without requiring an internet connection.
- Use predefined exchange rates.
- Provide quick access to conversion features.

### 🎨 User Interface

- Simple and clean design.
- Easy-to-use input fields.
- Currency selection controls.
- Clear conversion result display.

---

## 🔄 Application Workflow

```text id="3y0b5f"
       Open Currency Converter
                │
                ▼
       Enter Amount
                │
                ▼
      Select Source Currency
                │
                ▼
       Select Target Currency
                │
                ▼
       Calculate Conversion
                │
                ▼
       Display Result
```

---

## 🧮 Conversion Formula

The application uses a predefined exchange rate to calculate the converted amount.

```text id="1t7c6f"
Converted Amount = Input Amount × Exchange Rate
```

### Example

If:

- Input Amount = 100 USD
- Exchange Rate = 300 LKR

```text id="u3p0r1"
Converted Amount = 100 × 300

Result = 30,000 LKR
```

> Exchange rates in this example are for demonstration purposes only. Actual rates depend on the configured values in the application.

---

## 🛠️ Technology Stack

| Technology | Purpose |
|---|---|
| Flutter | Mobile Application Development |
| Dart | Programming Language |
| Material Design | User Interface |
| Android | Mobile Platform |

---

## 📂 Project Structure

```text id="t6m8kx"
currency_converter/
│
├── android/
├── ios/
├── lib/
│   ├── main.dart
│   ├── screens/
│   ├── widgets/
│   ├── models/
│   └── utils/
│
├── assets/
├── test/
├── pubspec.yaml
├── .gitignore
└── README.md
```

> Update the folder structure to match your actual project.

---

## 🚀 Getting Started

### Prerequisites

- Flutter SDK
- Dart SDK
- Android Studio
- VS Code (Optional)

### 1. Clone Repository

```bash id="w7d9p1"
git clone https://github.com/YOUR_USERNAME/currency-converter.git
```

### 2. Navigate to Project

```bash id="z9v1q4"
cd currency-converter
```

### 3. Install Dependencies

```bash id="x4k7s2"
flutter pub get
```

### 4. Run Application

```bash id="q8f2m6"
flutter run
```

### 5. Build Release APK

```bash id="j3r5n8"
flutter build apk --release
```

---

## 🖼️ Screenshots

Add screenshots of the implemented application.

Recommended screenshots:

- Home Screen
- Currency Selection
- Amount Input
- Conversion Result

Example:

```markdown id="y6u2e4"
![Home Screen](screenshots/home.png)

![Currency Selection](screenshots/currency_selection.png)

![Conversion Result](screenshots/conversion_result.png)
```

---

## 🔒 Application Limitations

- Uses predefined exchange rates.
- Exchange rates may not reflect current market values.
- No automatic online exchange rate updates.
- Offline conversion depends on the configured currency rates.

---

## 🔮 Future Improvements

- Live exchange rate API integration.
- Support for additional currencies.
- Currency conversion history.
- Favorite currencies.
- Online and offline mode.
- Automatic exchange rate updates.
- Improved conversion accuracy.

---

## 🎓 Project Purpose

This project was developed as a practical mobile application project to demonstrate skills in:

- Flutter Mobile Application Development.
- Dart Programming.
- User Interface Design.
- Mathematical Logic Implementation.
- User Input Handling.
- Problem Solving.

---

## 👨‍💻 Developer

**AMC Sandaruwan**

Information Technology Undergraduate

Sri Lanka Institute of Advanced Technological Education (SLIATE)

### Connect With Me

- GitHub: [Your GitHub Profile](https://github.com/YOUR_USERNAME)
- LinkedIn: [Your LinkedIn Profile](https://www.linkedin.com/)

---

## 📄 License

This project is developed for educational and portfolio purposes.

Add an appropriate open-source license if you intend to distribute the source code.
