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

_svelte install code_

[Bron](https://svelte.dev/docs/svelte)


***
