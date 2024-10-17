# Choices
In deze sprint maken wij een keuze in welk framework wij graag zouden ontdekken, en wat we hiervan vinden.

## Persoonlijke doel

De opdracht van deze sprint is om de site vanuit sveltekit volledig te herbouwen in een nieuw framework. Na 2 dagen over kopiëren en plakken heb ik nog niet zo heel veel geleerd, omdat mijn focus ligt op het product. Ik wil graag opnieuw beginnen, en echt een greep krijgen van de syntax, dan maar minder werk af.

## Framework

Ik heb gekozen voor het framework NEXT.JS, dit omdat het verder bouwt op de principes van react. En het een nieuwe stap richting de toekomst is.

### JSX

JSX (JavaScript XML) is een speciale manier om HTML en JavaScript samen te gebruiken in een programma. Het wordt vaak gebruikt in React, een bibliotheek om websites te maken.

## Notities

Welke dingen ben ik tegen gekomen? Wat zijn de verschillen met bijvoorbeeld svelte?


***


### Function based html

In Next.js, net als in React, wordt de UI meestal gemaakt met functiecomponenten. Elke pagina of component is een functie die JSX teruggeeft, een mix van HTML en JavaScript. Bijvoorbeeld:

```jsx
export default function Home() {
  return (
    <div>
      <h1>Welkom bij Next.js</h1>
    </div>
  );
}

```

***

### CSS Aanroepen

CSS aanroepen in NEXT.JS werkt net even anders dan een standaard html of in svelte. Doordat we de html in javascript schrijven, moeten de `class` atributen binnen een html element anders verwerkt worden

**Voorbeeld met plain html**
```html
    <div>
      <h1 class="hero-heading">Welkom bij Next.js</h1>
    </div>

```

**Voorbeeld met JSX**

```jsx
export default function Home() {
  return (
    <div>
      <h1 class= {styles.hero-heading}>Welkom bij Next.js</h1>
    </div>
  );
}

```

**Conclusie**

Zoals je in de voorbeelden ziet wordt in JSX de class name op de volgende manier aangeroepen: `class= {styles.hero-heading` , je roept dus eerst de `styles` aan en daarna pass de classname. De `styles` is bijvoorbeeld de `styles.css` die je als stylesheet gebruikt.

***
