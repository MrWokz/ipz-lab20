# Лабораторна робота №20. Патерн Prototype

**Мета:** створювати нові об'єкти копіюванням існуючих.

Сцена: `Assets/Lab20_Prototype/Scenes/Lab20_Prototype.unity`. Кнопка `Instantiate(prefab) — клон` створює клони з випадковим кольором і розміром.

## Що реалізовано
- `EnemyPrototype.cs` — абстрактний `EnemyPrototype` з `Clone()` (`MemberwiseClone`), `Goblin`, `Troll`, `Orc`; армія з 9 клонів.
- Обмеження клонування: `Squad` показує **поверхове** копіювання (спільний список) та **глибоке** (`DeepClone`).
- Unity: `Instantiate(enemyPrefab)` з наступною модифікацією клона (колір, розмір).
- **Самостійна робота:** `ArtifactData` (ScriptableObject-прототип, `Data/SwordPrototype.asset`) клонується через `Instantiate`.

## Порівняння `Clone()` та `Instantiate()`
`Clone()` — копія чистого C#-об'єкта (поля), контроль глибини копіювання на розробнику. `Instantiate()` копіює GameObject разом із компонентами чи ScriptableObject і реєструє його в сцені.

## Як відкрити
Відкрити теку проєкту в Unity Hub (**Unity 6.3 LTS, 6000.3.29f1**), відкрити сцену з теки `Assets/Lab20_Prototype/Scenes` і натиснути **Play**.
