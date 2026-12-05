# ![Nodelll — Minecraft mods and music](./assets/studio-banner.webp)

I write client-side Minecraft mods in Java with Fabric. I’m especially interested in what the game spends a frame drawing and how to measure it. Outside Minecraft, I play guitar and make beats.

## Display Model Optimizer

A shop window built from hundreds of item and block displays can keep the renderer busy even after you turn around. Display Model Optimizer checks which models are in view and reuses block geometry across frames.

I tested a scene with **600 displays** on an RTX 3070 using Complementary Unbound on High. With the displays behind the camera, enabling the mod raised average FPS from **180.8 to 325.9**. When I turned to face them, the gain was smaller, from **111.3 to 114.5**. I kept the display distance the same throughout.

[Download the mod](https://github.com/Nodelll/display-model-optimizer/releases) · [Explore the benchmarks](https://github.com/Nodelll/display-model-optimizer#performance-tests)

## ArtMap Pen Absolute

This experimental Fabric mod lets you use a Wacom pen on an in-game ArtMap canvas. Calibrate the four corners once you’re at the easel, hover to aim, and touch the tablet to draw. The alpha targets the One by Wacom CTL-472-S on Windows.

[Browse my fork](https://github.com/Nodelll/Minecraft-wacom-integration) · [Hardware test checklist (RU)](https://github.com/Nodelll/Minecraft-wacom-integration/blob/main/TESTING.md)

<details>
<summary>Прочитать по-русски</summary>

Я пишу клиентские моды для Minecraft на Java и Fabric. Мне интересно, на что игра тратит время при отрисовке кадра и как это измерить. Ещё я играю на гитаре и пишу биты.

**[Display Model Optimizer](https://github.com/Nodelll/display-model-optimizer/blob/main/README.ru.md)** помогает клиенту пропускать модели за пределами кадра и повторно использовать геометрию блоков. В сцене с 600 моделями на RTX 3070 с шейдерами Complementary Unbound на High средний FPS вырос со 180,8 до 325,9, когда модели были за спиной. При взгляде на них — со 111,3 до 114,5. Дальность отображения в обоих случаях была одинаковой.

**[ArtMap Pen Absolute](https://github.com/Nodelll/Minecraft-wacom-integration)** — мой форк экспериментального мода для рисования пером на холсте ArtMap. У мольберта отмечаешь четыре угла холста, наводишь перо и касаешься планшета, чтобы провести линию. Альфа рассчитана на One by Wacom CTL-472-S под Windows.

</details>
