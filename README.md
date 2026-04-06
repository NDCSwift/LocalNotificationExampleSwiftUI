# 🔔 Local Notifications Example (SwiftUI)

A SwiftUI app demonstrating how to schedule, deliver, and handle local notifications using `UNUserNotificationCenter` — covering permission requests, time-interval triggers, and notification actions.

---

## 🤔 What this is

This project shows the full local notification flow in SwiftUI: requesting authorization with `UNUserNotificationCenter`, scheduling notifications with `UNTimeIntervalNotificationTrigger` and `UNCalendarNotificationTrigger`, adding custom actions, and handling notification responses via the `UNUserNotificationCenterDelegate`.

## ✅ Why you'd use it

- **Permission request** — `requestAuthorization` with `.alert`, `.sound`, `.badge` options
- **Time interval trigger** — fire a notification after N seconds
- **Calendar trigger** — schedule notifications at a specific date/time
- **Notification actions** — add tappable buttons to notification banners
- **Delegate handling** — respond to notification taps when app is in foreground or background

## 📺 Watch on YouTube

[![Watch on YouTube](https://img.shields.io/badge/YouTube-Watch%20the%20Tutorial-red?style=for-the-badge&logo=youtube)](https://youtu.be/yTtB5eKrahM)

> This project was built for the [NoahDoesCoding YouTube channel](https://www.youtube.com/@NoahDoesCoding97).

---

## 🚀 Getting Started

### 1. Clone the Repo
```bash
git clone https://github.com/NDCSwift/LocalNotificationExampleSwiftUI.git
cd LocalNotificationExampleSwiftUI
```

### 2. Open in Xcode
- Double-click `NotificationExampleSwiftUI.xcodeproj`

### 3. Set Your Development Team
In Xcode: **TARGET → Signing & Capabilities → Team**

### 4. Update the Bundle Identifier
Change `com.example.MyApp` to a unique identifier (e.g., `com.yourname.LocalNotifications`).

---

## 🛠️ Notes

- Notifications must be tested on a physical device or simulator — the simulator supports local notifications in recent Xcode versions.
- If you see a code signing error, check that Team and Bundle ID are set.

## 📦 Requirements

- iOS 16+
- Xcode 15+
- Swift 5.9+

---

📺 [Watch the guide on YouTube](https://youtu.be/yTtB5eKrahM)
