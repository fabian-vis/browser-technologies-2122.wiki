# Wireflow / Breakdown schetsen week 1: 

![IMG_8044](https://user-images.githubusercontent.com/70572501/161923433-dfce29fd-663d-4b7a-ab19-ea64c09560b6.JPG)

## Vereisten voor de Enquete

* Studentgegevens (naam + nummer) verplicht

* Per vak

* * naam
* * docent(en)
* * weken waarin je het vak deed
* * beoordeling op schaal 1-10 van
* * lesstof (hoe moeilijk is het)
* * uitleg (hoe duidelijk is het uitgelegd)
* * eigen inzicht (hoe goed snap je het)
* Validatie: alles moet zijn ingevuld voordat je verder mag met het formulier. Geef duidelijke foutmeldingen.
* Als ik de enquete niet afkrijg, wil ik later weer verder gaan met waar ik ben gebleven.

## Progressive enhancement

Progressive enhancement zorgt dat de gebruiker de best mogelijke ervaring krijgt. De core functionaliteit van een website moet voor elke gebruiker beschikbaar zijn en deze kan verder "enhanced" worden door middel van het toevoegen van bijvoorbeeld CSS en Javascript.

Zie https://maggness.github.io/BT-Tim/opdracht1-BT-main/ voor een goed voorbeeld in het dagelijks leven.

### Opdracht

Het doel van de website is het invullen van de enquete. De core functionaliteit is dus dat de gebruiker zonder problemen de enquete kan invullen. 

Extra functionaliteit is:

* Als ik de enquete niet afkrijg, wil ik later weer verder gaan met waar ik ben gebleven.
* De gebruiker moet op de hoogte gebracht worden wanneer er een input niet ingevuld is.

![IMG_8063](https://user-images.githubusercontent.com/70572501/162169589-9009d6eb-63e9-4e45-9eb7-9cfcae213b06.JPG)

### De 3 lagen

**HTML**
(CSS disabled)

_Functional_

De core functionaliteit werkt. De gebruiker kan een formulier invullen.

**HTML + CSS**
(Javascript disabled)

_Usable_

Een stuk meer gebruiksvriendelijk. Er wordt alleen niet gebruik gemaakt van localStorage en als required niet ondersteund word word er geen validatie check gedaan.

**HTML + CSS + Javascript**

_Enhanced_

De volledige experience. Er zit een validatie check en localstorage bij.

## Prototype testing (testverslag)
Ik heb als device een IOS gekregen. Ik heb getest op een oude iPod touch. Hierbij werkte de Flexbox soms niet lekker en required werkte niet. Ook werkte de min max values niet. Dit ga ik proberen te fixen.

De flexbox werd niet helemaal ondersteund op IOS 3 dus heb ik ervoor gekozen om flexbox te vervangen met display: block. Om te centeren heb ik niet meer gebruik gemaakt van ``` align-items: center ``` maar van ``` margin 0 auto ```. voor de rest werkt de css prima en de styling ziet er goed uit zelfs op een oudere device.

###  Onderzoek naar required werkend krijgen in oudere safari browsers

Ookal kan de gebruiker de website prima gebruiken zonder dat required werkt is het wel fijn al zou required werken voor mensen die de enquete antwoorden gaan bekijken. Zo voorkom je dat mensen bijvoorbeeld geen naam of studentnummer invullen wat vervelend kan zijn. 

1 van de oplossingen is het gebruiken van javascript. Hiermee kan ik kijken of er bepaalde inputs niet ingevuld zijn en vervolgens geeft die een melding dat er nog velden moeten ingevuld worden.

Bron: https://stackoverflow.com/questions/23261301/required-attribute-not-work-in-safari-browser

###  Onderzoek naar het bewaren van data bij een refresh

De volgende stap bij Progressive enhancement was het opslaan van ingevulde inputvelden bij een refresh of reload.

Bron: https://webscraping.pro/save-input-value-on-page-refresh-using-sessionstorage/

###  Feature detection

@supports werkt niet op IOS safari dus heb ik er geen gebruik van gemaakt.

Voorbeelden van feature support:

CSS
```css
@supports (flex-flow: row) and (flex: 1) {

  main {
    display: flex;
  }

  main div {
    padding-right: 4%;
    flex: 1;
  }

  main div:last-child {
    padding-right: 0;
  }

}
```

Javascript

```js
if (window.matchMedia("(max-width: 480px)").matches) {
  // run JavaScript in here.
}
```

Bron: presentatie van Peter-Paul en https://developer.mozilla.org/en-US/docs/Learn/Tools_and_testing/Cross_browser_testing/Feature_detection

### Andere opmerkelijke zaken

Om standaard styles van browsers weg te halen kan je gebruik maken van het volgende:
* -moz-appearance: none;
* appearance: none;

Safari heeft soms een extra duwtje in de rug nodig met:
* -webkit-

Dit is allemaal getest in de oude browser van de iPod touch met IOS 3
* Let werkte niet 
* Position: absolute, fixed werkt niet
* Gradient werkt niet
* Font display werkt niet




