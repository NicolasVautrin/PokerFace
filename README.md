# PokerFace

`nn.PokerFace` is a 1v1 [Robocode](https://robocode.sourceforge.io/) robot driven by small neural networks. It adapts to its opponent during the battle.

## Download

Latest version: [nn.PokerFace_1.9.1.jar](https://github.com/NicolasVautrin/PokerFace/releases/download/v1.9.1/nn.PokerFace_1.9.1.jar)

Copy the file into the `robots` folder of your Robocode installation. The robot is compiled for Java 8 and also runs on newer versions.

## How it plays

- **Movement:** wave surfing. Networks estimate where each enemy bullet can go, and another one scores the possible paths.
- **Gun:** several aiming networks, weighted during the battle by how well each one predicts the opponent.
- **Bullet power:** chosen by a network from the hit chances of both robots and their energy.
- **Bullet shield:** against predictable guns, PokerFace stands still and shoots the incoming bullets. It keeps doing so only while this scores better than dodging. This part is not a network.

The networks were trained offline. The robot has no table of known opponents and saves nothing between battles.

## Versions

| Version | Date       | Changes                                                        |
|:--------|:-----------|:---------------------------------------------------------------|
| 1.9.1   | 2026-12-25 | Declares the use of an LLM. The robot plays exactly as in 1.9. |
| 1.9     | 2026-12-23 | First public release                                           |

## Use of AI

Most of the code was written by an LLM, Claude Opus 5.6, under the direction of the author. The robot declares it with the [LLMProperties](https://robowiki.net/wiki/LLMProperties) `robot.llm` and `robot.llm.model`.

## Thanks

To the [RoboWiki](https://robowiki.net/) community, whose published ideas on wave surfing, targeting and bullet shielding made this robot possible.

Author: Nicolas Vautrin
