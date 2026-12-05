# ![Nodelll — Minecraft mods and music](./assets/studio-banner.webp)

I build client-side Minecraft mods with Java and Fabric. I like figuring out where a frame goes when a build fills up with models. When I’m away from Minecraft, I play guitar and make beats.

## Display Model Optimizer

A shop window can contain hundreds of item and block displays. My mod checks which models are in view and reuses block geometry so the client spends less time preparing each frame.

Here’s what happened when I changed the camera view in a **600-display test**. I used an RTX 3070 at 1080p with Complementary Unbound on High and kept the same display distance throughout.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/benchmark-dark.svg">
  <img src="./assets/benchmark-light.svg" width="720" alt="Average FPS with the mod off and on. Facing the displays, 111.3 to 114.5. Looking away, 180.8 to 325.9. Behind a wall, 117.2 to 165.3. Behind glass, 114.9 to 117.2.">
</picture>

<details>
<summary>Compare the same four views without shaders</summary>

| Camera view | Mod off · FPS | Mod on · FPS |
| --- | ---: | ---: |
| Facing the displays | 292.9 | 304.2 |
| Looking away | 1022.7 | 1251.7 |
| Displays behind a wall | 293.4 | 639.8 |
| Displays behind glass | 288.2 | 298.4 |

</details>

[Download on CurseForge](https://www.curseforge.com/minecraft/mc-mods/display-model-optimizer) · [GitHub releases](https://github.com/Nodelll/display-model-optimizer/releases) · [Read the test method and limitations](https://github.com/Nodelll/display-model-optimizer#performance-tests)

## ArtMap Pen Absolute

My fork of an experimental Fabric mod for drawing on an ArtMap canvas with a One by Wacom CTL-472-S on Windows. At the easel, aim at each corner and press <kbd>F6</kbd> to mark it. Press <kbd>F8</kbd> to switch to the pen, hover to aim, then touch the tablet to draw.

[Browse the fork](https://github.com/Nodelll/Minecraft-wacom-integration) · [Hardware test checklist (RU)](https://github.com/Nodelll/Minecraft-wacom-integration/blob/main/TESTING.md)

<details>
<summary>Прочитать по-русски</summary>

Я пишу клиентские моды для Minecraft на Java и Fabric. Мне интересно, на что игра тратит время при отрисовке кадра и как это измерить. Ещё я играю на гитаре и пишу биты.

**[Display Model Optimizer](https://github.com/Nodelll/display-model-optimizer/blob/main/README.ru.md)** помогает клиенту пропускать модели за пределами кадра и повторно использовать геометрию блоков. В сцене с 600 моделями на RTX 3070 с шейдерами Complementary Unbound на High средний FPS вырос со 180,8 до 325,9, когда модели были за спиной. При взгляде на них — со 111,3 до 114,5. Дальность отображения в обоих случаях была одинаковой.

**[ArtMap Pen Absolute](https://github.com/Nodelll/Minecraft-wacom-integration)** — мой форк экспериментального мода для рисования пером на холсте ArtMap. У мольберта отмечаешь четыре угла холста, наводишь перо и касаешься планшета, чтобы провести линию. Альфа рассчитана на One by Wacom CTL-472-S под Windows.

</details>
