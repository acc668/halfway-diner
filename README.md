# Last Call at the Halfway Diner

*A roadside diner that only appears in the fog, where the recently departed stop for one last meal, and you're the cook who has to get it right.*

**Last Call at the Halfway Diner** is a short, single-player narrative game for Roblox. You work the night shift at a diner between life and death, cooking for travelers who can't quite let go. Every dish you make is a conversation, and by dawn you'll have to make a choice of your own.

> **Status:** In development
> **Play it:** *Roblox link coming soon*
> **Design doc:** *link coming soon*

---

## Features

- **Cooking as dialogue.** How you cook, season and serve each dish is how you talk to the customer.
- **Comfort vs. Truth.** Every customer needs either comfort or honesty. Read them right and they move on; read them wrong and they stay.
- **Five customers, five stories.** A trucker, a couple saying goodbye, a widower, a man in denial, and one last customer who is about you.
- **Environmental storytelling.** The radio, the kitchen timer, your blank name tag: the diner is telling you something.
- **Three endings,** shaped by how you played the whole night.
- **Your character, your choice.** Pick your name, pronouns and look before the shift begins.
- Runs in about 15–20 minutes, on PC and mobile.

## Built with

- [Roblox Studio](https://create.roblox.com/) and Luau
- [Rojo](https://rojo.space/) for syncing code from VS Code into Studio
- Git and GitHub for version control

## Project structure

```
src/
  shared/      ReplicatedStorage: content data (customers, dialogue) and RemoteEvents
  server/      ServerScriptService: NightDirector, ChoiceTracker, CookingStation,
               ClueController, EndingResolver
  client/      StarterPlayerScripts: DialogueUI, CharacterSetupUI, CameraController
default.project.json
```

Story content (each customer's order, dialogue and choices) is kept in data tables, separate from the systems that run it. New customers can be added without new code.

## Systems overview

| System | Responsibility |
| --- | --- |
| `NightDirector` | Runs the night as a state machine: intro, customers, quiet beats, finale, ending |
| `DialogueSystem` | Plays lines and branching choices from data |
| `CookingStation` | Turns station interactions into Comfort/Truth choices |
| `ChoiceTracker` | Holds the player's choices and customer outcomes |
| `ClueController` | Advances environmental clues through the night |
| `EndingResolver` | Checks conditions and plays the correct ending |

## Running locally

1. Install [Rojo](https://rojo.space/docs/v7/getting-started/installation/) (CLI and Studio plugin).
2. Clone this repository:
   ```
   git clone https://github.com/acc668/halfway-diner.git
   cd halfway-diner
   ```
3. Start the Rojo server:
   ```
   rojo serve
   ```
4. Open Roblox Studio, open the Rojo plugin and click **Connect**.
5. Press **Play** to test.

## Roadmap

- [ ] **Phase 1, Foundation:** grey-box diner, dialogue and cooking systems, first customer playable
- [ ] **Phase 2, Content:** all customers, clues, character setup, endings, building and lighting pass
- [ ] **Phase 3, Polish and ship:** playtesting, audio, UI, mobile pass, publish, trailer, postmortem

## License

The **source code** in this repository is released under the [MIT License](LICENSE).

The **story, characters, dialogue, world and art assets** of *Last Call at the Halfway Diner* are © 2026 Alexandra Curry, all rights reserved. They are not covered by the MIT License and may not be reused without permission.

## Author

**Alexandra Curry**: writing, narrative design, game design, scripting, building and UI
[Portfolio](https://alexandracurry.dev) · [itch.io](https://itch.io/dashboard) · [LinkedIn](https://www.linkedin.com/in/alexandra-curry-35530733b/)
