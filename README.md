# Paw Feast

A casual arcade game made with Flutter: move your cat, catch the falling food, and dodge the trash.

Built with [FlutLab](https://flutlab.io), the online Flutter IDE.

## How to play

- Drag left or right to move the cat.
- Catch food to score points.
- Missing food or catching trash costs 1 HP. The run ends when HP reaches 0.

## Game modes

| Mode | HP | Goal |
| --- | --- | --- |
| Campaign | 3 | Reach the target score in each of the 9 stages. Remaining HP decides how many stars you earn, and the first clear of each stage pays coins. |
| Endless | 5 | Chase the highest score while the food falls faster and faster. Includes golden food, coin rewards, and Treat Rain, a short burst of extra food with no trash. |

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

Consumable items from the shop. Each lasts 20 seconds.

| | Ability | Price | Effect |
| :---: | --- | --- | --- |
| <img src="assets/ability/magnet.png" alt="Magnet" height="60"> | Magnet | 200 | Pulls food toward the cat. |
| <img src="assets/ability/shield.png" alt="Shield" height="60"> | Shield | 500 | Blocks all damage. |

## Running the project

### On FlutLab

Import the project into [FlutLab](https://flutlab.io) and run it from the browser. See the [FlutLab docs](https://flutlab.io/docs) for help.

### Locally

Requires the [Flutter SDK](https://docs.flutter.dev/get-started) with Dart 3.

```bash
flutter pub get
flutter run
```

To run it in Chrome:

```bash
flutter run -d chrome
```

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
assets/                   # Sprites, backgrounds, audio, and fonts
```

## Notes

- Coins, unlocked cats, stage progress, and high scores are kept in memory, so they reset when the app restarts.
