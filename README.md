# Survivors: A Choice-Based Story Game

WEB-115 Final Project — Group 5

## Team

| Team member | Role |
| --- | --- |
| Ming Chen | Project lead and game engine |
| David Kirby Dean | Story and gameplay design; Mermaid flowchart |
| Daniel Santiago Freire Leyton | Documentation |

Ming and David developed the original game concept together. Daniel joined the team later.

## About the game

Three weeks after a deadly mist swept through Mist Creek, you leave your home with a radio, a knife, and a broadcast about Haven, a walled settlement to the north. Search the hospital or grocery store, choose a route through the forest or along the highway, and decide how to face Haven's guards. Your supplies, information, and allies affect how the journey ends.

The story has three endings: **A New Beginning**, **Survival at a Cost**, and **The Final Journey**.

## How to play

- Enter a traveler name and select **Start Game**.
- Click the story box or press **Space** or **Enter** to advance dialogue. Click while text is appearing to show the full line.
- Select a choice when options appear. Use **Tab** and **Enter** to navigate choices by keyboard.
- Use the **Story Log** and **Backpack** buttons to review what happened and the items you collected.
- **Save** stores your progress in this browser. **Continue Game** resumes a saved game from the title screen.
- Use **Music** to turn the soundtrack on or off. **Home** returns to the title screen.

Serve the project from a local web server so the browser can load the item data from `data/items.json`.

## Project structure

- `index.html` — page structure
- `css/style.css` — game styles
- `js/game.js` — game engine and interactions
- `js/story.js` — scenes, dialogue, choices, and endings
- `data/items.json` — backpack item details
- `img/background/` — scene artwork
- `img/characters/` — character artwork
- `img/items/` — backpack and item icons
- `audio/` — soundtrack files

## Story flowchart

```mermaid
flowchart TD
    A([Start: Mist Creek]) --> B[Return home]
    B --> C[Find radio and hear Haven broadcast]
    C --> D{Search where?}
    D -->|Hospital| E[Find medical supplies and more information]
    D -->|Grocery store| F[Find food and meet a scavenger]
    E --> G[Leave town]
    F --> G
    G --> H{Choose a route}
    H -->|Highway| I{Sneak or confront the roadblock?}
    I -->|Sneak| J[Reach Haven without losing supplies]
    I -->|Confront| K[Lose supplies and knife]
    K --> J
    H -->|Forest| L{Help Asha?}
    L -->|Help| M[Gain an ally and Haven information]
    L -->|Continue alone| N[Find a map to Haven]
    M --> O[Reach Haven]
    N --> O
    J --> O
    O --> P{Face the gate}
    P -->|Show proof| Q{Supplies + information at least 2?}
    Q -->|Yes| R([A New Beginning])
    Q -->|No| S([Survival at a Cost])
    P -->|Force entry| T{Have an ally?}
    T -->|Yes| S
    T -->|No| U([The Final Journey])
```