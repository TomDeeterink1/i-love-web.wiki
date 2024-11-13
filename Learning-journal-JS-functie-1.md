# Kleuren aanpassen op datum

## Definitie van kleuren binnen de code

```js

  const colors = {
        herfst: ["#95160b", "#D9831A", "#F2AB27"],
        winter: ["#17007c", "#97cdff", "#129bb8"],
        lente: ["#5e8d5a", "#f68f3c", "#ee6f68"],
        zomer: ["#ff4e50", "#fc913a", "#f9d62e"]
    };

    const shadows = {
        herfst: ["6px 6px 0px 0px rgba(149, 22, 11, 0.4)", "6px 6px 0px 0px rgba(217, 131, 26, 0.4)", "6px 6px 0px 0px rgba(242, 171, 39, 0.4)"],
        winter: ["6px 6px 0px 0px rgba(23, 0, 124, 0.4)", "6px 6px 0px 0px rgba(151, 205, 255, 0.4)", "6px 6px 0px 0px rgba(18, 155, 184, 0.4)"],
        lente: ["6px 6px 0px 0px rgba(94, 141, 90, 0.4)", "6px 6px 0px 0px rgba(246, 143, 60, 0.4)", "6px 6px 0px 0px rgba(238, 111, 104, 0.4)"],
        zomer: ["6px 6px 0px 0px rgba(255, 78, 80, 0.4)", "6px 6px 0px 0px rgba(252, 145, 58, 0.4)", "6px 6px 0px 0px rgba(249, 214, 46, 0.4)"]
    };


```


***


## volledige datum functie

```js
function getSeason() {
        const today = new Date();
        const month = today.getMonth() + 1; // Months are 0-based
        const day = today.getDate();

        if ((month === 3 && day >= 21) || (month > 3 && month < 6) || (month === 6 && day <= 20)) {
            return 'lente'; // Spring
        } else if ((month === 6 && day >= 21) || (month > 6 && month < 9) || (month === 9 && day <= 20)) {
            return 'zomer'; // Summer
        } else if ((month === 9 && day >= 21) || (month > 9 && month < 12) || (month === 12 && day <= 20)) {
            return 'herfst'; // Autumn
        } else {
            return 'winter'; // Winter
        }
    }

```

### Datum bepalen (detail)

```js
        const today = new Date();
        const month = today.getMonth() + 1; // Months are 0-based
        const day = today.getDate();

```

* Ik gebruik `new Date()` op de huidige datum op te halen, zou je hier bijvoorbeeld "08-23-25" neerzetten, krijg je die exacte datum. Let wel op: het zijn amerikaanse datums dus begin je met de maand.

* Ik gebruik `getMonth()` om de maand te ontvangen, omdat de `getMonth` op nul begint, doe ik +1.
* Ik gebruik `getDate()` om de exacte dag eruit te halen.

Hier krijg ik dus vervolgens een exacte datum uit, die we in de volgende functie zullen gebruiken.


***


## Bepalen of datum binnen een bepaalde maand valt

```js
 if ((month === 3 && day >= 21) || (month > 3 && month < 6) || (month === 6 && day <= 20)) {
            return 'lente'; // Spring
        } else if ((month === 6 && day >= 21) || (month > 6 && month < 9) || (month === 9 && day <= 20)) {
            return 'zomer'; // Summer
        } else if ((month === 9 && day >= 21) || (month > 9 && month < 12) || (month === 12 && day <= 20)) {
            return 'herfst'; // Autumn
        } else {
            return 'winter'; // Winter
        }
```

### Logical operators in deze functie

* `If else` statement (om te filteren in opties).
* `===` is strictly equal.
* `&&` checked of beide truthy of falsy zijn.
* `>=` groter dan of gelijk.
* `>=` kleiner dan of gelijk.
* `||` checkt of anderen of eentje ook goed is.
* `>` groter dan.
* `<` kleiner dan.


### Wat doet de functie?

De functie controleerd of de `day` uit de vorige functie gehaald is. Binnen een pebaald tijdframe past (maanden), hierna `returnt` de functie een waarde: lente, zomer , herfst of winter.


***


## Het doorgeven van waardes 

Uiteindelijk willen we de kleuren binnen een tijdframe krijgen. Die worden door de vorige functie meegegeven, hier kunnen we vervolgens op een logische wijze elementen aan binden uit de site.

```js
function setHoverEffects(seasonColors, seasonShadows) {
        const buttons = document.querySelectorAll(".season-button");
        const heroitems = document.querySelectorAll(".hero, .about ,.acces");

        heroitems.forEach((heroitem, index) => {
            const backgroundcolor = seasonColors[index % seasonColors.length];

            heroitem.style.backgroundColor = backgroundcolor;
        })
        buttons.forEach((button, index) => {
            const hoverColor = seasonColors[index % seasonColors.length];
            const hoverShadow = seasonShadows[index % seasonShadows.length];

            // Set inline styles for hover effect
            button.addEventListener("mouseover", () => {
                button.style.backgroundColor = hoverColor;
                button.style.boxShadow = hoverShadow;
            });
            button.addEventListener("mouseout", () => {
                button.style.backgroundColor = ""; // Reset background
                button.style.boxShadow = ""; // Reset shadow
            });
        });
    }

```

### Wat doet deze functie?

De functie zorgt ervoor dat op `:hover` de buttons een kleur krijgen die binnen de seizoenen passen. Waarom ik dit alleen op `:hover` doe, kan je lezen op de site.

uit eindelijke call ik de functie.


***


## Wat nu?

Hij werkt nog niet helemaal, dus ik moet weer verder rotzooien met de code :(.