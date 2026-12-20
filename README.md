<div align="center">

# ⚔️ Lords of Steel

A turn-based tactical RPG for the terminal, written in Java. Build a roster of fighters, pick their race and alignment, gear them up and watch dice-driven duels unfold turn by turn.

![Java](https://img.shields.io/badge/Java_8+-0d1117?style=flat-square&logo=openjdk&logoColor=f89820)
![OOP](https://img.shields.io/badge/OOP-inheritance_·_polymorphism-0d1117?style=flat-square)
![License](https://img.shields.io/github/license/Voldwyce/Lords-Of-Steel?style=flat-square&color=a371f7)

<img src="./screenshot.png" width="520" alt="Lords of Steel title screen and main menu in the terminal" />

</div>

## Features

- **Character management:** create, edit and delete characters from a menu.
- **4 races × 2 alignments:** every race comes in an *Order* and a *Chaos* version, each with its own passive (8 playable classes).
- **Weapons** with different stats that change how a character fights.
- **Levels and experience:** characters level up from their fights and get stronger.
- **Automatic combat with a full log:** every roll, hit, dodge and point of damage is printed as it happens.
- **ASCII art interface** with coloured output.

## Combat system

Fights are turn-based: one character attacks while the other tries to dodge, and the roles swap every turn.

| Step | Rule |
|---|---|
| **Roll** | Every attempt rolls three 25‑sided dice |
| **Attack** | Hits if the roll ≤ the attacker's Attack score (PA) |
| **Dodge** | Avoids the hit if the roll ≤ the defender's Dodge score (PE) |
| **Damage** | Otherwise the defender loses health (PS) equal to the attacker's Damage (PD) |

### Races and passives

| Race | Specialty |
|---|---|
| **Nan** (dwarf) | Damage |
| **Humà** (human) | Resistance |
| **Mitjà** (halfling) | Dodge |
| **Maia** | Attack chance |

| Alignment | Passive |
|---|---|
| **Ordre** (Order) | Restores 10 % of the character's starting health |
| **Caos** (Chaos) | After a roll, tries a counter-attack at 50 % of its Attack score |

## How it's built

Classic object-oriented design: an abstract `Personatge` (character) base class, one subclass per race and one per race + alignment (`NanOrdre`, `MaiaCaos`…), `Ordre` and `Caos` passives as interfaces, plus `Arma` (weapon) and `Dau` (die).

```
LordsOfSteel/src/lordsofsteel/
├── LordsOfSteel.java      # menus, game loop and combat
├── Personatge.java        # base character: stats, level, weapon
├── Nan / Huma / Mitja / Maia.java          # races
├── *Ordre.java / *Caos.java                # race + alignment classes
├── Ordre.java / Caos.java                  # passives
├── Arma.java              # weapons
└── Dau.java               # dice
```

## Run it

Requires **Java 8 or newer**.

```bash
git clone https://github.com/Voldwyce/Lords-Of-Steel.git
cd Lords-Of-Steel/LordsOfSteel
javac -d out src/lordsofsteel/*.java
java -cp out lordsofsteel.LordsOfSteel
```

You can also open the `LordsOfSteel` folder in NetBeans or IntelliJ and run it from there. The in-game text is in Catalan.
