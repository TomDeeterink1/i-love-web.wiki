# Wat is sveltekit
SvelteKit is een tool om websites en webapps te maken. Het is gebaseerd op Svelte, een eenvoudig en snel JavaScript-framework. Met SvelteKit kun je snel werkende websites bouwen, omdat het veel werk automatisch voor je doet, zoals het snel laden van pagina's. Het is geschikt voor zowel kleine als grote projecten.

Ze claimen ook nog eens (wat ook in veel gevallen klopt) dat de laattijden zelfs sneller zijn dan native....

## Installeren van sveltekit

Ik heb svelte geinstalleerd in een lege repo op mijn account.

``` js
npm create svelte@latest myapp
cd myapp
npm install
npm run dev
```
[Bron](https://svelte.dev/docs/introduction)

## Data retrieval met svelte 6-9-24

Het lijkt erop dat de data retrieval voor de persoonkaart gewoon in de `+page.svelte` kan.
Dit doe ik op dit moment met Onmount, hiermee kan je makkelijker een functie(component) aanroepen.

dit is de manier om het via de client side te renderen, om via de server te renderen is het handig om [deze instructions te lezen](https://github.com/fdnd-task/your-tribe-for-life-squad-page/blob/main/docs/INSTRUCTIONS.md)

```js
<script>
    import { onMount } from 'svelte'; //import onmount
  import { get } from 'svelte/store';

    let person = {}; //verklaar person

    const getapi = async () => {
        const res = await fetch("https://fdnd.directus.app/items/person/14"); //api fetch
        const data = await res.json(); //data fetch
        console.log(data); //console log voor data retrieval
        person = data.data; //verklaar de data aan het persoon person
    }

    // gebruik onmount om de functie uit te voeren
    onMount(() => {
        getapi();
    });
</script>

```

_svelte api code_

[Bron](https://svelte.dev/docs/svelte)

### Note  8-9-24

Om een loading state te maken, kan je het object (in dit geval de person) en definitie van `null` geven. Hierdoor kan je wachten tot dat de data er is en er een if else van maken.

_Voorbeeld code server_

```js

<script>
    import { onMount } from 'svelte'; //import onmount
  import { get } from 'svelte/store';

    let person = null; 

    const getapi = async () => {
        const res = await fetch("https://fdnd.directus.app/items/person/14"); //api fetch
        const data = await res.json(); //data fetch
        console.log(data); //console log voor data retrieval
        person = data.data; //verklaar de data aan het persoon person
    }

    // gebruik onmount om de functie uit te voeren
    onMount(() => {
        getapi();
    });
</script>

```

_svelte code_

``` svelte

{#if person} 
    <!-- Als person data geladen is, laat dit zien -->
    <h1>{person.name} {person.surname}</h1> 
{:else}
        <!-- Als person data aan het laden is, laat dit zien -->
    <h1>Loading...</h1>
{/if}

```


***

### Note 9-9-24

Het is interresant om te zien hoe je nu de geladen data kan aanroepen in ejs was dit als volgt: ` <%= person.surname %> ` , nu met svelte wordt dit met de volgende code aangeroepen `{person.surname}`.

Dit werkt zowel als een `href` als een element zoals een `h1` .

_Voorbeeld code_

```svelte

<picture class="desktop-image">
        <source srcset="{person.avatar}?&format=webp" alt="tom" type="image/webp" width="109px" height="109px">
        <img loading="lazy" src="{person.avatar}" alt="tom" width="109px" height="109px">
     </picture>

    <h1>{person.name} {person.surname}</h1> 

    <p>{person.bio}</p>
    <ul>
        <li><a href="{person.github_handle}">Github</a></li>
        <li><a href="{person.website}">Website</a></li>
    </ul>
    

```
***

### Note 16-9-24

**Het inladen van server side data**

Tijdens de college's hebben we gezien en geoefend hoe het werk om server side content in te laden met directus. Eerder in mijn leerproces heb ik dit al eens gedaan via de client side. 

Om server side data in te laden moet je eerst een paar stappen doorgaan om het werkend te krijgen. Vooral het installeren van de directus package en de juiste bestanden aanmaken vond ik een behoorlijke uitdaging.

Uiteindelijk is het mij wel gelukt dit te doen met behulp van de tutorial en GPT 4.0.

Ik vond het interesant om deze 2 manieren te oefenen en te bestuderen.

***

### Note 16-9-24

**Werken in 1 document (`page.svelte`)**

Het werken in 1 document vindt ik een hele fijne manier van werken, zo heb je alle code die je nodig hebt gewoon in een file staan.

**Een paar voordelen die ik heb gezien**

* Je hoeft niet meer overal classes voor aan te maken, omdat de code van bijvoorbeeld css alleen voor deze pagina werkt zal dit niet andere elementen in de site gaan overschrijven.

* Het is erg overzichtelijk om te werk te gaan in een document, zo houd je code netjes bij elkaar. Dit scheelt ernorm veel opzoek werk in super grote en complexe css bestanden.

* Hoewel we hier nog niet mee bezig zijn, is het interessant om te bekijken hoe dit in zijn werk zou gaan met componenten. En hoe relatief makkelijk dit in te laden is over de hele site.

### Note 20-9-24

**Werken in layouts**

Met layouts kan je bijvoorbeeld headers overal laten voorkomen, deze werken erg handig als je een globale header wil. Ook kan je per pagina een sub-header toevoegen in een nieuwe layout.

Door een layout succesvol te gebruiken scheelt dit extra css, en extra copy pasting van partials.

Een layout eindig je altijd met een `<slot></slot>`

[Bron](https://learn.svelte.dev/tutorial/layouts)