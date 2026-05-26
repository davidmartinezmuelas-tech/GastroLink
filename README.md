# GastroLink

Android food ordering app with real-time nutritional tracking and an AI assistant for meal recommendations.

Built with Kotlin and Jetpack Compose as a DAM (Desarrollo de Aplicaciones Multiplataforma) final project.

---

## Features

- **Individual and group orders** — each participant manages their own cart and nutritional profile
- **Real-time macro tracking** — calories, protein, carbohydrates, and fat update as you add items
- **AI meal assistant** — conversational chatbot accessible from any screen, powered by Groq Llama 3.3 70B
- **AI recommendations** — personalized suggestions based on your nutritional goals and current order
- **Order history** — full breakdown of past orders with nutritional data and export options
- **Premium Demo mode** — unlocks nutritional profiles, AI features, and detailed statistics (no payment needed)

---

## Architecture

Clean Architecture with strict layer separation:

```
app/
├── ui/          # Jetpack Compose screens, ViewModels, AppUiState
├── domain/      # Use cases and business logic (pure Kotlin, no Android deps)
├── data/        # Room DAOs, repositories, Ktor network calls
└── model/       # Data classes shared across layers
```

State is managed through a single `AppViewModel` holding a centralized `AppUiState`. All business logic lives in the `domain` layer and is covered by unit tests.

---

## Tech Stack

| Area | Technology |
|---|---|
| Language | Kotlin 2.0 |
| UI | Jetpack Compose + Material 3 |
| Architecture | MVVM + Clean Architecture |
| Local storage | Room 2.6 + DataStore |
| Networking | Ktor Client |
| Navigation | Jetpack Navigation Compose |
| AI backend | Groq API (llama-3.3-70b) via Node.js proxy |
| Code quality | Detekt static analysis |
| Image loading | Coil Compose |

---

## Getting Started

**Requirements:** Android Studio, JDK 17+, Android API 26+

```bash
git clone https://github.com/davidmartinezmuelas-tech/GastroLink.git
```

Open in Android Studio, let Gradle sync, and run on an emulator or device.

The AI proxy backend is hosted on Render. The first request after a period of inactivity may take 20–30 seconds to respond while the server wakes up. Subsequent requests are fast.

To unlock Premium Demo features: **Settings → Premium Demo → Enable**.

---

## AI Backend

The AI assistant and recommendations route through a Node.js proxy deployed on Render.com. The proxy handles API key management and rate limiting so no credentials are needed in the Android app.

```
Android app  →  Node.js proxy (Render)  →  Groq API  →  llama-3.3-70b
```

---

## Testing

Unit tests cover domain layer use cases. Room integration tests cover database operations.

```bash
# Run all tests from Android Studio or:
./gradlew test
./gradlew connectedAndroidTest
```
