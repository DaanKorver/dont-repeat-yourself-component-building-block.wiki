Voordat ik begon met bouwen heb ik voor mijzelf een plan geschets. Ik heb vantevoren uitegdacht hoe ik mijn carousel code wou laten werken en vervolgens ben ik dat gaan uitwerken. Ik merkte dat dit super goed werkte omdat ik alleen maar mijn geschreven stappenplan hoefte uit te schrijven naar code.

![IMG_7719](https://user-images.githubusercontent.com/30351629/204761636-1b03be00-b08c-4229-bcf6-d3054aaeb060.jpeg)

## Svelte motion
Het mooie aan svelte motion is dat je super toffe easings kan toevoegen zoals: ExpoIn, BackOut, BounceOut en nog veeeel meer!

Een klein voorbeeld van svelte motion met de `tweened`

```js
// Maak een tweened store aan
const animation = tweened(0, {duration: 300, easing: expoInOut);

// Zet de value van de store van 0 naar 1 doormiddel van incrementaties op basis van de duratie en ease.
tweened.set(1)

```

Dit heb ik vervolgens gebruikt in mijn carousel

```js
// Percentage die iedere keer getransformd moet worden op basis van alle items in de carousels (en de 2 clones aan het begin en eind)
// Als er 3 items zijn is dit dus 20% omdat 3 + 2 = 5. 100 / 5 = 20;
const shiftAmount = 100 / (slides.length + clones);
// Het eerste item (de clone) wordt naar links getranslate want het 2de item in de array is eigenlijk de eerste
const slideOffset = tweened(-shiftAmount);

// In mijn carousel functie doe ik vervolgens het volgende
// Ik hou een index bij die gelinkt is aan de huidige carousel slide (Dit gebruik als als array index)
slideOffset.set(-(index + 1) * shiftAmount);
```






