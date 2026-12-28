<div align="center">

# Paw Feast

**Catch the food, dodge the trash, and keep your cat happy.**

A casual arcade game made with Flutter.

![Flutter](https://img.shields.io/badge/Flutter-3-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-3-0175C2?logo=dart&logoColor=white)
![Made with FlutLab](https://img.shields.io/badge/Made%20with-FlutLab-7B3FE4)

<img src="docs/images/main-menu.jpg" alt="Main menu with an orange cat in a food bowl" width="23%">
<img src="docs/images/choose-mode.jpg" alt="Mode selection with Campaign and Endless" width="23%">
<img src="docs/images/campaign.jpg" alt="Campaign map with nine stages" width="23%">
<img src="docs/images/treat-rain.jpg" alt="Endless mode during Treat Rain" width="23%">

</div>

## How to play

- Drag left or right to move the cat.
- Catch food to score points.
- Missing food or catching trash costs 1 HP. The run ends when HP reaches 0.

## Game modes

| Mode | HP | Goal |
| --- | --- | --- |
| **Campaign** | 3 | Reach the target score in each of the 9 stages. Your remaining HP decides how many stars you earn, and clearing a stage for the first time pays coins. |
| **Endless** | 5 | Chase the highest score while the food falls faster and faster. |

Endless also has:

- **Golden food:** worth 100 points instead of 50.
- **Coin rewards:** 100 coins for every 1,000 points.
- **Treat Rain:** 8 seconds of extra food with no new trash, triggered every 2,000 points.

## Cats

Coins unlock new cats in the shop. Each one has its own passive skill.

| | Cat | Price | Passive | Effect |
| :---: | --- | --- | --- | --- |
| <img src="assets/pets/white/wt.png" alt="White cat" height="60"> | White | Free | Beginner's Luck | The first trash hit does no damage and grants a shield that blocks the next hit. |
| <img src="assets/pets/orange/og.png" alt="Orange cat" height="60"> | Orange | 800 | Snack Bonus | +300 score for every 12 food items eaten. |
| <img src="assets/pets/black/bl.png" alt="Black cat" height="60"> | Black | 800 | Second Chance | Survives a fatal hit with 1 HP, once per run. |
| <img src="assets/pets/persia/ps.png" alt="Persia cat" height="60"> | Persia | 1000 | Glass Cannon | Always has 1 HP, but earns 3x score. |
| <img src="assets/pets/maine/mc.png" alt="Maine cat" height="60"> | Maine | 1200 | Big Appetite | Restores 1 HP for every 15 food items eaten. |

## Abilities

Single-use items from the shop. Each lasts 20 seconds.

| | Ability | Price | Effect |
| :---: | --- | --- | --- |
| <img src="assets/ability/magnet.png" alt="Magnet" height="60"> | Magnet | 200 | Pulls food toward the cat. |
| <img src="assets/ability/shield.png" alt="Shield" height="60"> | Shield | 500 | Blocks all damage. |

## How it works

- **No game engine:** the game runs on regular Flutter widgets, with a timer that updates movement and collisions every 30 ms.
- **Cat skills:** each cat has its own class that reacts to events such as eating food or taking damage, so the game loop does not need a special case for every cat.
- **Fair collisions:** trash has a smaller hit area than food, which makes near misses more forgiving.
- **Audio:** music and sound effects use [`audioplayers`](https://pub.dev/packages/audioplayers), the only package added on top of Flutter.

## Running the project

You need the [Flutter SDK](https://docs.flutter.dev/get-started) with Dart 3.

```bash
git clone https://github.com/Farel028/pawfeast.git
cd pawfeast
flutter pub get
flutter run
```

To play in the browser, use `flutter run -d chrome`.

You can also import the project into [FlutLab](https://flutlab.io), the online Flutter IDE it was built with, and run it there.

## Project structure

```text
lib/
├── main.dart             # App entry point and main menu
├── game_screen.dart      # Game loop, collisions, and controls
├── campaign_page.dart    # Stage selection
├── shop_menu_page.dart   # Cat and ability shop
├── audio/                # Music and sound effects
├── game/                 # Food, stages, shop data, and passive skills
└── widgets/              # Buttons, bars, and popups
docs/images/              # README screenshots
assets/                   # Sprites, backgrounds, audio, and fonts
```

## Limitations

Progress is kept in memory, so coins, unlocked cats, stage progress, and high scores reset when the app restarts.
