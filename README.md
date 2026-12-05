![Nodelll — code, sound and curiosity](./assets/header.svg)

I build client-side Minecraft mods with Java and Fabric. I like figuring out where a frame spends its time, especially in builds packed with custom furniture and decorations. I also write small tools to automate repetitive work.

Away from the editor, I play guitar, make beats and work on sound design.

## Display Model Optimizer

A piece of custom furniture in Minecraft can use several `item_display` and `block_display` entities. My mod cuts down the work the client does to draw them. It reuses geometry for supported block models and skips displays outside the camera’s view.

I tested it in a scene with **600 displays** split evenly between items and blocks. The benchmark covers the same scene with shaders on and off.

[Download the mod](https://github.com/Nodelll/display-model-optimizer/releases) · [See the benchmark results](https://github.com/Nodelll/display-model-optimizer#performance-tests) · [Browse the source](https://github.com/Nodelll/display-model-optimizer)

<details>
<summary><strong>На русском</strong></summary>

Я пишу клиентские моды для Minecraft на Java и Fabric. Люблю разбираться, на что уходит время при отрисовке кадра, и автоматизировать рутинные задачи. Ещё играю на гитаре, пишу биты и занимаюсь саунд-дизайном.

**Display Model Optimizer** я сделал для мест, где много декора, например для залов с витринами и кастомной мебелью. Мод повторно использует геометрию блочных моделей и пропускает объекты за пределами кадра. Для тестов я использовал сцену с 300 моделями предметов и 300 моделями блоков. Замеры проводил с шейдерами и без них.

[Скачать мод](https://github.com/Nodelll/display-model-optimizer/releases) · [Документация на русском](https://github.com/Nodelll/display-model-optimizer/blob/main/README.ru.md)

</details>
