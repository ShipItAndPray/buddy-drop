# BuddyDrop

Daily compressed archive of Claude Code `/buddy` sightings. Track the rarest finds.

**[Live Demo](https://shipitandpray.github.io/buddy-drop/)**

## What is this?

BuddyDrop is a community sightings tracker for Claude Code's `/buddy` tamagotchi pets. Report where you spotted buddies across X, GitHub, Discord, and Slack -- the app deterministically generates species and rarity from usernames using Mulberry32 PRNG.

## Features

- **Submit sightings** -- enter a username and source platform
- **18 species** with ASCII sprites across 5 rarity tiers (Common to Legendary)
- **Daily feed** with newest sightings first, rarest highlighted with gold border
- **7-day archive** with historical tabs and seeded data
- **Stats dashboard** -- species breakdown, rarest find, total count
- **Compress Archive** -- simulated Brotli compression with size comparison
- **Export as JSON** -- download any day's sightings
- **Dark theme**, newspaper-style layout, fully mobile responsive
- **Zero dependencies** -- single HTML file, localStorage only

## Species & Rarity

| Rarity | Chance | Species |
|---|---|---|
| Common | 60% | Duck, Goose, Blob, Cat, Penguin, Turtle, Snail |
| Uncommon | 25% | Rabbit, Owl, Mushroom, Cactus, Robot |
| Rare | 10% | Ghost, Octopus |
| Epic | 4% | Dragon, Axolotl |
| Legendary | 1% | Capybara, Chonk |

## Run locally

Just open `index.html` in a browser. No build step, no server.

## License

MIT
