
# Responsive Web Design Article

[Article link](https://web.dev/articles/new-responsive)


***

## Wat wist ik nog niet?

**Container queries**

Met container queries kan je gemakkelijk bepaalde elmenten responsive maken. Doordat je een container bewerkt en niet de gehele pagina, kan je dingen zoals een button heel goed responsive maken. Dit allemaal op basis van hoeveel ruimte ze hebben.

[Bron](https://web.dev/articles/new-responsive)

**Soorten container type**

1. Size
   
   De query is gebaseerd op de inline- en blockafmetingen van de container. Dit zorgt ervoor dat de container wordt beperkt in lay-out, stijl en grootte

2. Inline-size
   De query is gebaseerd op de inline-afmetingen van de container. Het past lay-out-, stijl- en inline-groottebeperkingen toe op het element.
 
3. Normal
   Het element is geen querycontainer voor container-afmetingsqueries, maar blijft wel een querycontainer voor container-stijlqueries.

[Bron](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_containment/Container_queries#using_container_queries)

**Hoe ga ik container queries toepassen?**

Zeker bij de componenten waar ik forms gebruik of buttons. Zoals in de header of mobile menu, hier staan veel elementen die op deze manier erg  snel responsive gebouwd kunnen worden.


***


**Scoped styles (new, nog niet in css)**

_Scoped styles allow for pass-through and component-specific styling to avoid naming collisions, something that many frameworks and plugins like CSS modules already enable us to do within frameworks. This spec would now allow us to write encapsulated styles natively for our components with readable CSS without the need to adjust the markup._

[Bron](https://web.dev/articles/new-responsive)



