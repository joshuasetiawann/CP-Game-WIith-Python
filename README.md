<div align="center">

# 🎮 CP Games — Python Game Collection

**Explore classic game mechanics through small Python games.**

![Python 3](https://img.shields.io/badge/Python-3-3776AB?style=flat&logo=python&logoColor=white)
![Pygame Games](https://img.shields.io/badge/Pygame-Games-3D8C40?style=flat)
![Platform Desktop](https://img.shields.io/badge/Platform-Desktop-5B5FC7?style=flat)

</div>

---

This repository contains a copy of the **CPGames / Games** project by **Zhenchao Jin (CharlesPikachu)**. It is kept here for learning and experimentation; the original game collection, code, and attribution belong to that upstream project.

[Upstream project](https://github.com/CharlesPikachu/Games) · [Game catalog and original documentation](CPGAMES-REFERENCE.md) · [License](LICENSE) · [Citation](CITATION.cff)

![Gameplay preview included with the original collection](docs/screenshot.gif)

*Existing upstream gameplay preview bundled in this repository.*

## What's inside

The collection includes games such as Snake, Tetris, Pac-Man, Minesweeper, Flappy Bird, Sokoban, and tower defense. Each game's implementation and resources are grouped under [cpgames/core/games/](cpgames/core/games/).

It uses Python game and desktop libraries including Pygame, Pyglet, Cocos2d, PyQt5, and PyAudio. Some games need audio, microphone, or graphics support.

## Install this checkout

Use Python 3 in a virtual environment on a computer with a graphical desktop:

```bash
git clone https://github.com/joshuasetiawann/CP-Game-WIith-Python.git
cd CP-Game-WIith-Python
python -m venv .venv
```

Activate the environment (`.venv\Scripts\Activate.ps1` on PowerShell, or `source .venv/bin/activate` on macOS/Linux), then install:

```bash
python -m pip install -e .
```

Native audio/GUI dependencies may require additional OS packages. The dependency versions are not locked, so compatibility can vary with your Python and operating-system versions.

## Launch a game

Save this as `play.py` at the repository root:

```python
import random
from cpgames import cpgames

client = cpgames.CPGames()
games = client.getallsupported()
client.execute(random.choice(list(games.values())))
```

Run `python play.py`. See the [original game catalog](CPGAMES-REFERENCE.md#support-list) for individual game names and source folders.

## Credits and usage

Preserve the upstream [LICENSE](LICENSE) and [CITATION.cff](CITATION.cff). The upstream README states that game media, including music, fonts, and pictures, belong to their respective authors and that the collection is for learning, with commercial use prohibited. The code license does not grant ownership of those third-party assets.

The full upstream README is retained in [CPGAMES-REFERENCE.md](CPGAMES-REFERENCE.md), including its catalog, links, and citation.
