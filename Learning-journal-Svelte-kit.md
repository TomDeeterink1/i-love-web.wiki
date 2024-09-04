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

## Data retrieval met svelte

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

### Note 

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

### Note 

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