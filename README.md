# ![Nodelll — Minecraft mods / audio](./assets/studio.svg)

Я разрабатываю моды для Minecraft на Java и Fabric. В игре мне интереснее всего разбираться с рендерингом. В музыке люблю весь путь от гитарного риффа до готового бита.

## Что меняется, когда игрок отворачивается от витрины?

В Minecraft витрину можно собрать из десятков отдельных моделей предметов и блоков. Даже когда декорации уходят из кадра, клиент может тратить время на их подготовку. Такую работу я исследую в **[Display Model Optimizer](https://github.com/Nodelll/display-model-optimizer)**. Мод учитывает границы моделей при проверке видимости и повторно использует геометрию блоков.

Для замеров я собрал сцену из **300 моделей предметов и 300 моделей блоков**. Вот средний FPS с шейдерами Complementary Unbound на пресете High. В обоих режимах дальность отображения одинаковая.

| Где находятся модели | Мод выключен | Мод включён |
| --- | ---: | ---: |
| Перед камерой | 111,3 FPS | 114,5 FPS |
| За спиной игрока | 180,8 FPS | 325,9 FPS |
| За непрозрачной стеной | 117,2 FPS | 165,3 FPS |
| За стеклом | 114,9 FPS | 117,2 FPS |

[Скачать мод](https://github.com/Nodelll/display-model-optimizer/releases) · [Условия теста и результаты без шейдеров](https://github.com/Nodelll/display-model-optimizer#performance-tests) · [Документация на русском](https://github.com/Nodelll/display-model-optimizer/blob/main/README.ru.md)

<details>
<summary><strong>English</strong></summary>

I make client-side Minecraft mods with Java and Fabric. Outside Minecraft, I play guitar and produce beats.

**Display Model Optimizer** explores how much work the client still does after a player turns away from a display. The mod uses model bounds to check visibility and caches block geometry. In my 600-display test with Complementary Unbound on High, enabling the mod raised average FPS from 180.8 to 325.9 with the displays behind the camera. Facing them, the same comparison was 111.3 to 114.5 FPS.

[Download](https://github.com/Nodelll/display-model-optimizer/releases) · [Read the benchmark and its limitations](https://github.com/Nodelll/display-model-optimizer#performance-tests)

</details>
