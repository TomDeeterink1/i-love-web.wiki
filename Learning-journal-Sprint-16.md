
# Responsive Web Design Article

[Article link](https://web.dev/articles/new-responsive)

Tijdens de les heb ik verschillende dingen gehoord over een nieuwe manier van responsive layouts. Hier heb ik zelf nog een deep dive in gedaan. Ook heb ik dit vervolgens gedocumenteerd, zodat ik er meer van kan leren.


***

## Wat wist ik nog niet?

**Container queries**

Met container queries kan je gemakkelijk bepaalde elmenten responsive maken. Doordat je een container bewerkt en niet de gehele pagina, kan je dingen zoals een button heel goed responsive maken. Dit allemaal op basis van hoeveel ruimte ze hebben.

[Bron](https://web.dev/articles/new-responsive)

**`@Container`**

`@Container` is de qeury die je gebruikt om een container aan te roepen, verder heb je ook nog andere calls:

1. `<container-name>`
2. `<container-qeury`

**Verchillende logische keywords**

Binnen de `@Container` kan je verschillende logische keywords gebruiken om makkelijk aan te geven hoeveel verschillende soorten opties je wil meegeven aan de container qeury.

1. `And` gebruikt twee of meer opties.
2. `or` gebruikt twee of meer opties.
3. `not ` negeert de conditie.

**Soorten container type**

1. Size
   
   De query is gebaseerd op de inline- en blockafmetingen van de container. Dit zorgt ervoor dat de container wordt beperkt in lay-out, stijl en grootte

2. Inline-size

   De query is gebaseerd op de inline-afmetingen van de container. Het past lay-out-, stijl- en inline-groottebeperkingen toe op het element.
 
3. Normal

   Het element is geen querycontainer voor container-afmetingsqueries, maar blijft wel een querycontainer voor container-stijlqueries.

[Bron](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries#using_container_queries)

**Meetbare units**

De container query heeft ook zijn eigen units om meet te meten, deze hebben allemaal een bepaalde waarde waar je vervolgens bijvoorbeeld de breedte of hoogte kan bepalen.

_Verschillende units_

1. `cqw` 1% van de breedte.
2. `cqh ` 1% van de hoogte.
3. `cqi` 1% van de inline grootte (horizontaal).
4. `cqb` 1% van de grootte (verticaal).
5. `cqmin` De kleinste waarde van `cqi` of `cqb`.
6. `cqmax` De grooste waarde van `cqi` of `cqb`.

**Hoe ga ik container queries toepassen?**

Zeker bij de componenten waar ik forms gebruik of buttons. Zoals in de header of mobile menu, hier staan veel elementen die op deze manier erg  snel responsive gebouwd kunnen worden.


***


**Scoped styles (new, nog niet in css)**

_Scoped styles allow for pass-through and component-specific styling to avoid naming collisions, something that many frameworks and plugins like CSS modules already enable us to do within frameworks. This spec would now allow us to write encapsulated styles natively for our components with readable CSS without the need to adjust the markup._

[Bron](https://web.dev/articles/new-responsive)



