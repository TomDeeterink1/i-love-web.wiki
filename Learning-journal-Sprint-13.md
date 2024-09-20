# Leervragen sprint 13 2/9/24

**Vraag 1**

Hoe kan ik sveltekit leren, en toepassen binnen een complex project?

**Vraag 2:**

Hoe ga ik samenwerken binnen 1 project met svelte?

**Vraag 3:**

Hoe ga ik mijn documentatie op orde krijgen deze sprint?

***


# Analyse / team 2/9/24

## Afspraken team

* **Dagen aanwezig:** Maandag, woensdag ,vrijdag.
* **Communicatie:** Teams, Discord

[Link naar github issue](https://github.com/rutgerkock/your-tribe-for-life-squad-page/issues/5)

## Team canvas

<img width="909" alt="Schermafbeelding 2024-09-02 om 15 28 56" src="https://github.com/user-attachments/assets/623c4a39-1308-4a2c-b401-e0199c9b5dec">

[Link naar github issue](https://github.com/rutgerkock/your-tribe-for-life-squad-page/issues/2)


***

# Ontwerpen 

## Profile card 13/9/24

Voor de profile card ben ik gewoon gaan coderen met een idee in mijn hoofd, een ontwerp maken is voor mij al snel erg statisch. Ik wilde proberen te zien wat er zou gebeuren als ik mijn gang zou gaan met allemaal soorten css. Daar is uiteindelijk een product uitgekomen wat eigenlijk praktisch nergens op slaat. Maar waar ik wel veel plezier in heb gehad om het te maken.

Ook heb ik heir een stuk geleerd over dat designs niet altijd helpen binnen een proces, soms moet je gewoon starten en kijken waar je strand.

Ik heb deze inspiratie op gedaan na de eerste We love Web voor dit jaar. Ik wilde meer proberen, zonder daar een direct plan voor te maken.

## Squad page 5/9/24

<img width="976" alt="Schermafbeelding 2024-09-03 om 15 53 03" src="https://github.com/user-attachments/assets/edc28178-fb14-418f-a801-08cd3b70e16b">

[Link naar het volledige design](https://www.figma.com/design/J4guvv1IQuFA6Mht2MKqpx/squadpage-design?node-id=0-1&t=9pVPgAzIBiCkFghj-1)


[Link naar github issue](https://github.com/rutgerkock/your-tribe-for-life-squad-page/issues/1)

***

# Bouwen

## Profile card 15/9/24

Bij het bouwen van de profile card heb ik gebruik gemaakt van een complexere css code dan normaal. Ik heb verschillende tranforms gebruikt, en met meerdere pseudo states een cool effect gemaakt.

Door deze code gaan 2 lightsabers aan en maken ze een vechtende beweging naar elkaar toe. 

```css

& .lightsaber1{
                box-shadow: 40px 0px 20px  black;
                transition: ease-in 0.4s;
                position: absolute;
                margin-top: -20px;
                content: "";
                height: 10px;
                width: 48px;
                border-radius: 2px;
                background-color: red;
                    &::before{
                        border-radius: 2px;
                    position: fixed;
                    content: "";
                    height: 12px;
                    margin-top: -1px;
                    margin-left: -2px;
                    width: 50px;
                    background-color: rgb(63, 63, 63);
                    box-shadow: inset 0px 0px 5px rgb(19, 19, 19);
                    }
            }
            & .lightsaber2{
                box-shadow: 40px 0px 20px  black;
                border-radius: 2px;
                transition: ease-in 0.4s;
                position: absolute;
                margin-top: 20px;
                content: "";
                height: 10px;
                width: 48px;
                background-color: blue;
                border-radius: 2px;
                    &::before{
                    position: fixed;
                    border-radius: 2px;
                    content: "";
                    height: 12px;
                    width: 50px;
                    margin-top: -1px;
                    margin-left: -2px;
                    background-color: rgb(160, 160, 160);
                    box-shadow: inset 0px 0px 5px rgb(19, 19, 19);
                    }
            }
            &:hover{
                transform: none;
                cursor: pointer;
                & .lightsaber1, .lightsaber2{
                width: 300px;
                transition: ease-in 0.4s;
                }
                & .lightsaber1{
                    box-shadow: 40px 0px 20px  red;
                    transform: rotate(25deg) translateY(92px);
                    
                }
                & .lightsaber2{
                    box-shadow: 40px 0px 20px blue;
                    transform: rotate(-25deg) translateY(-92px);
                }

            }

```

**MAtrix3d**

Ook heb ik in dit project voor het eerst gewerkt met `Matrix3D` . Dit vond ik een super interessante transform om mee te testen. 
Ik weet niet precies of dit een functie is die je in het bedrijfsleven veel zou gebruiken, maar het is voor eigen creatieve projecten zeker leuk om te gebruiken.

```css
 transform: matrix3d(0.9958652, -0.0027093, 0, -0.13e-05, -0.019669, 0.704708, 0, -0.0008721, 0, 0, 1, 0, 0, 35, 0, 1);

```

Deze matrix3d is vooral te zien in de eerste state van mijn kaart, op hover gaat deze namelijk weg.

## Squad page 9/9/24
[Link naar github issue](https://github.com/rutgerkock/your-tribe-for-life-squad-page/issues/3)
***
# Integreren
## Profile card

Ik heb mijn profile card live gezet met hulp van vercel, dit heb ik met de squadpage niet kunnen doen. Dit omdat iemand anders deze issue had, ik vond het een fijne manier van live zetten en ik heb geen errors ondervonden.

Ik heb hem ook live gezet met client side data retrieval, dit omdat ik dit graag wilde proberen binnen mijn eigen project.

[Link naar profile card](https://your-tribe-for-life-profile-card-taupe.vercel.app/)
## Squad page
***

# Testen
## Profile card

## Squad page

***

# MoSCoW planning 16/9/24

MoSCoW-planning is een manier om te bepalen wat het belangrijkste is in een project, vooral als je weinig tijd of middelen hebt. Het helpt om te kiezen welke taken of functies als eerste moeten gebeuren.

De letters in **MoSCoW** staan voor vier prioriteiten:

1. **Must have**: Deze dingen zijn essentieel. Zonder dit faalt het project.
2. **Should have**: Belangrijk, maar niet cruciaal. 
3. **Could have**: Leuke extra’s. Fijn om te hebben, maar niet nodig.
4. **Won't have**: Dit is nog niet van toepassing.

Deze methode wordt veel gebruikt in **Agile** projecten.


## MoSCoW planning in ons team

[Link naar team planning squadpage](https://github.com/users/rutgerkock/projects/7)

## MoSCoW planning voor mijn profile card

na vandaag ben ik toch begonnen met een planning voor mijn kaart. Eerst wist ik niet zeker of dit de moeite waard was, nu zie ik het als een goede manier om te oefenen met planningen.

[Link naar eigen planning](https://github.com/users/TomDeeterink1/projects/7)

