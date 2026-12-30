<a id="readme-top"></a>

<p align="center">
  <img src="docs/media/cover.png" alt="The Derby Game" width="100%">
</p>

<p align="center">
  <b>A native Android arcade game with tilt controls, power-ups, and a location-based Hall of Fame.</b>
</p>
<p align="center">
  <a href="#showcase">Showcase</a> · <a href="#demonstration">View Demo</a>
</p>

---

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white" alt="Kotlin">
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white" alt="Android">
  <img src="https://img.shields.io/badge/Google_Maps-4285F4?style=flat&logo=googlemaps&logoColor=white" alt="Google Maps">
</p>

## About The Project

The Derby Game is an Android arcade game I built for the "User Interface Development" course. You run a basketball court with the ball in your hands, get past the defenders, and collect trophies on the way.

It is written in Kotlin in Android Studio, with a grid-based court, an MVC-style structure, and 3D cartoon characters.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Showcase

<p align="center">
  <img src="docs/media/01.png" alt="Home screen with difficulty and game mode settings" width="32%">
  <img src="docs/media/02.png" alt="Dodge defenders and grab trophies on a 5-lane court" width="32%">
  <img src="docs/media/03.png" alt="Power-ups: bonus points, shield, extra life and speed boost" width="32%">
  <br>
  <img src="docs/media/04.png" alt="The referee calls the second foul" width="32%">
  <img src="docs/media/05.png" alt="Game over screen: save the score or play again" width="32%">
  <img src="docs/media/06.png" alt="Hall of Fame with example scores and a map" width="32%">
</p>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Demonstration
<div align="center">

https://github.com/user-attachments/assets/4e834202-1765-4345-a27c-e653dfe3761f
</div>

<p align="right">(<a href="#readme-top">back to top</a>)</p>
## Key Features

- **Two Control Modes**: On-screen arrows, or a **Tilt Mode** that reads the accelerometer.
- **Two Difficulty Levels**: Hard runs the game loop twice as fast as Easy.
- **Power-Ups**: A bonus trophy worth 50 points, a 4-second shield, an extra life, and a speed boost.
- **Hall of Fame**: Saves the top 10 scores on the device with SharedPreferences and Gson.
- **Location on the Map**: Each score keeps the place it was set. Tap it and Google Maps zooms there.
- **Sound and Vibration**: The music drops under sound effects, and every foul comes with a whistle and a vibration.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Structure

The project follows an MVC-style structure. `model` holds the game objects, `logic` runs the rules, and the activities and fragments handle the screens.

```text
com.example.myproject
├── 📂 adapter          # ScoreAdapter (RecyclerView)
├── 📂 enum             # DefenderType, FoulType, TrophyType
├── 📂 fragment         # HighScoreFragment, MapFragment
├── 📂 interface        # CallbackHighScore
├── 📂 logic            # Business Logic (GameManager, GameGridManager, TiltDetector,GameTicker)
├── 📂 model            # Data Entities (AttackPlayer, BaseObject, Defender, Trophy)
├── 📂 utilities        # Constants, Score, SharedPreferencesManager, SignalManager ,VibrationManager , App
├── 📝 GameActivity.kt       # Main Game Loop & Sensors
├── 📝 HighScoreActivity.kt  # Leaderboard Container
├── 📝 HomeActivity.kt       # Main Menu & Settings
└── 📝 ResultActivity.kt     # End Game Logic

```

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites

- **Android Studio**: Narwhal 3 Feature Drop (2025.1.3) or newer
- **Min SDK**: 27 (Android 8.1)
- **Google Maps API key**: for the map in the Hall of Fame

### Installation

1. Clone the repo: `git clone https://github.com/roeizalah/edu-the-derby-game-android.git`
2. Open the project in Android Studio and let Gradle sync.
3. Add your key to `local.properties`: `MAPS_API_KEY=your_api_key_here`
4. Run the app on an emulator or a phone. Tilt Mode works best on a real phone.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage

**How to Play:**

- **Start**: Choose a difficulty and a game mode, then press **TIP OFF**.
- **Controls**: Tap the arrows, or tilt the phone left and right in Tilt Mode.
- **Speed**: In Tilt Mode, tilt the phone forward or back to change the pace.
- **Goal**: Avoid the defenders and collect trophies. Three fouls end the game.
- **Hall of Fame**: Save your score with your name, then tap it to see where you set it.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Author

**Roei Zalah** · [GitHub](https://github.com/roeizalah)
