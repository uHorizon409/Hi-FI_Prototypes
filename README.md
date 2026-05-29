# LevelUpLife — Hi-Fidelity Prototype

This repository contains the high-fidelity prototype for the LevelUpLife mobile application, developed as part of the INSY7311 Summative Project at The Independent Institute of Education.

LevelUpLife is a gamified productivity application aimed at students that converts academic and personal tasks into game-style quests. The prototype demonstrates the application of selected design principles from Schneiderman's eight golden rules of interface design and the visual design principles covered in Learning Unit 6.

## Project Structure

```
leveluplife-hifi-prototype/
├── index.html         landing page that links to all eleven screens
├── styles.css         shared design tokens and component styles
└── screens/           one HTML file for each screen of the prototype
    ├── 01_N1_Shortcuts.html
    ├── 02_N2_Closure.html
    ├── 03_N3_MemoryLoad.html
    ├── 04_N4_Consistency.html
    ├── 05_N5_PreventErrors.html
    ├── 06_NAV_Navigation.html
    ├── 07_L1_Hierarchy.html
    ├── 08_L2_Balance.html
    ├── 09_L3_Proximity.html
    ├── 10_L4_Contrast.html
    └── 11_L5_WhiteSpace.html
```

## Running the Prototype Locally

The prototype is built with plain HTML and CSS and does not require a build step or server. To view it, open `index.html` in any modern web browser. The individual screens can also be opened directly from the `screens/` folder.

## Screens

Screens prefixed with N apply Schneiderman's golden rules of interface design. Screens prefixed with L apply visual design principles from Learning Unit 6.

| Screen | Principle | Source |
| --- | --- | --- |
| N1 Shortcuts | Enable Frequent Users to Use Shortcuts | Schneiderman |
| N2 Closure | Design Dialogues to Yield Closure | Schneiderman |
| N3 Memory Load | Reduce Short-Term Memory Load | Schneiderman |
| N4 Consistency | Strive for Consistency | Schneiderman |
| N5 Prevent Errors | Prevent Errors | Schneiderman |
| NAV Navigation | Navigation and Menus | LU5 |
| L1 Hierarchy | Hierarchy | LU6 |
| L2 Balance | Balance | LU6 |
| L3 Proximity | Proximity | LU6 |
| L4 Contrast | Contrast | LU6 |
| L5 White Space | White Space | LU6 |

## Design System

Colours and typography are defined as CSS custom properties at the top of `styles.css`. The prototype uses Inter for all text and a dark theme palette built around a primary purple (#6C47FF) and a gold accent (#F5A623) for XP rewards. Component styles for the phone frame, quest cards, buttons, bottom navigation bar and badge grid are also defined in `styles.css` and shared across all screens.

## Author

Ophec Funis (ST10089492)
INSY7311 Information Systems 3A
The Independent Institute of Education
