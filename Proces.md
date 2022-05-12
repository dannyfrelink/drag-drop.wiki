## Week 1 (testen):

Voor de eerste week vond ik het lastig om een begin te maken. Ik merkte dat het creëren van een design voor één persoon die je totaal niet kent, lastig is. Nu besloot ik om gewoon een simpel ontwerp te creëren waarbij ik mij vooral focuste op de functionaliteiten van de drag & drop. Hierbij had ik dus nog totaal geen concept bedacht en wachtte ik hiervoor eerst de test af.

Wanneer de test uiteindelijk plaats had gevonden, kon ik mij eindelijk gaan richten op een creëren van een concept. Wij hadden als groep naar zijn hobby's gevraagd en daaruit bleek dat hij boeken lezen en bier drinken. Het leek mij dus leuk om dit te betrekken in mijn concept. Verder heb ik ook meerdere bevindingen gedaan over hoe hij zijn toetsenbord gebruikt. Hij maakt namelijk niet gebruik van de 'standaard' toetsen voor navigeren met het toetsenbord. Hier zal ik dus rekening mee moeten houden met mijn concept. Hieronder zijn mijn bevindingen te vinden.

```
Gebruikt het toetsenbord moeizaam
Maakt geen gebruik van de tab toets
Gebruikt HJKL voor navigeren in plaats van de pijltjes
- Google HJKL navigeren om erachter te komen wat hij gebruikt ipv tab en enter
Gebruikt zowel het toetsenbord als de trackpad
- Vooral soms voor klikken

Geen tijd voor hobby’s (grapje)
- Bandjes bezoeken
- Bier drinken
- Boek lezen
- Klooien met computers
Houdt wel van een grapje
- Mag wel grappig ontwerp zijn dus

Boekt trein naar werk een dag van tevoren
Trein naar huis kort van tevoren
- Moet maximaal een uur van tevoren
```

## Week 2:

Met de bevindingen van week 1 had ik genoeg informatie om te gaan werken aan een fatsoenlijk product. Zoals ik al had aangegeven heb ik gewerkt aan een drag & drop en wil ik als thema's bier en boeken gebruiken. Voor mijn concept kan Marijn dus bierflesjes en boeken verplaatsen met gebruik van zijn toetsenbord. Ik besluit om eerst te gaan werken aan het weergeven van de thema's. Hiervoor maak ik 2 sections aan waarin ik de images zet.

Vervolgens zorg ik ervoor dat je van thema kan wisselen door radio buttons te gebruiken. Echter merk ik dat je de pijltjes toetsen moet gebruiken om tussen de radio buttons te navigeren. Aangezien Marijn (bijna) geen gebruik maakt van de pijltjes toetsen, wil ik dit dus op een andere manier gaan doen. Ik besluit de radio buttons te verwijderen en de thema's te wisselen aan de hand van de klik op een bepaalde knop. Van de eerste test kan ik mij herinneren dat de spatiebalk een prettige knop was voor Marijn. Vandaar dat ik ervoor kies om met de spatiebalk de thema's om te wisselen.

```js
// On click 'spacebar'
if (keyCode === 32) {
    sections.forEach(section => {
        section.classList.toggle('hidden');
    });
}
```

Zoals ik al zei, gebruikt Marijn niet vaak te pijltjes toetsen. Hiervoor maakt hij vaker gebruik van de H, J, K en L toetsen. Ik besluit dus om ervoor te zorgen dat hij de images kan verplaatsen met deze toetsen. Aangezien het een kleine moeite is, houd ik de functie om het met de pijltjes toetsen te doen ook gewoon in mijn concept. Wanneer er naar een volgende anchor wordt genavigeerd, zorg ik ervoor dat deze stopt met verplaatsen door de eventListener en de styling van de focus weer te verwijderen.

```js
anchors.forEach(anchor => {
    anchor.addEventListener('focus', event => {
        event.preventDefault();
        anchors.forEach(a => {
            a.classList.remove('dragged');
            a.removeEventListener('keydown', moveKeys);
        });
        anchor.classList.add('dragged');
        anchor.addEventListener('keydown', moveKeys);
    });

    const moveKeys = e => {
        const keyCode = e.keyCode;
        // On click 'H' or 'left arrow'
        if (keyCode === 37 || keyCode === 72) {
            anchor.style.left = parseInt(anchor.style.left) - 15 + "px";
        }
        // On click 'K' or 'top arrow'
        else if (keyCode === 38 || keyCode === 75) {
            anchor.style.top = parseInt(anchor.style.top) - 15 + "px";
        }
        // On click 'L' or 'right arrow'
        else if (keyCode === 39 || keyCode === 76) {
            anchor.style.left = parseInt(anchor.style.left) + 15 + "px";
        }
        // On click 'J' or 'bottom arrow'
        else if (keyCode === 40 || keyCode === 74) {
            anchor.style.top = parseInt(anchor.style.top) + 15 + "px";
        }
    }
});
```

Verder maakt Marijn ook geen gebruik van de TAB toets. Voor nu kon hij telkens naar de volgende image navigeren door gebruik te maken van deze toets, maar dat wil ik dus gaan aanpassen. Het bouwen van de functionaliteiten van de TAB toets vond ik lastig om duidelijke uitleg bij te vinden. Met wat hulp van Daan (de student-assistent) kwamen wij op het idee om gebruik te maken van een javascript counter. Telkens als er op een knop wordt geklikt, gaat de counter 1 omhoog en wordt de focus dus verplaatst naar het volgende item. Om door te kunnen blijven loopen door de items, reset ik de waarde van de counter als het boven de waarde komt van het aantal items. Aangezien je met `SHIFT + TAB` voorheen naar vorige items kon navigeren, en ik deze functionaliteit dus niet meer heb, besluit ik om een andere knop te gebruiken voor het terug navigeren. Ik gebruik voor terug navigeren de 'O' knop en voor verder navigeren de 'P' knop.

```js
// On click 'O'
if (keyCode === 79) {
    counterTab--;
    if (counterTab < 0) {
        counterTab = 14
    }
}
// On click 'P'
if (keyCode === 80) {
    counterTab++;
    if (counterTab === 15) {
        counterTab = 0
    }
}
// Add focus to next anchor
if (counterThemeSelector % 2 === 1) {
    arrayBookAnchors[counterTab].focus();
} else {
    arrayBeerAnchors[counterTab].focus();
}
```

### Huidig prototype:

![Prototype week 2](https://github.com/dannyfrelink/drag-drop/blob/main/public/images/readme/prototype-week2.png)

### Test 2:

Uiteraard hadden we deze week wederom de mogelijkheid om te testen met Marijn. Hierbij wilde ik vooral testen wat hij vond van het idee, maar ook of hij nog functionaliteiten miste in mijn concept. Eigenlijk kwam hij door te testen al gauw genoeg met een aantal punten waar ik nog aandacht aan kon besteden. Dit heb ik hieronder allemaal op een rijtje gezet. Ook had ik nog gevraagd naar of hij de knoppen die ik had gekozen, prettig ervaarde. Dit waren voor hem prima knoppen om te gebruiken, dus dit kan ik zo houden.

```
Alle biertjes al eens geprobeerd (grapje)
Sleepfunctie ook toevoegen
Edge detectie
Z-index zetten op hulpteksten
Goed idee
- Alleen nog een doel toevoegen aan de drag & drop
- Al gedronken / nog proberen
```

## Week 3:

De laatste week is van start gegaan en daarom is het tijd om de puntjes op de i te zetten. Hiervoor is het eigenlijk zaak om alle gekregen feedback, van de testsessie van vorige week, toe te gaan passen. Ik begin hiervoor met de functionaliteiten, aangezien ik denk dat ik hier het meeste werk aan heb. Het makkelijkste van alle punten is het toevoegen van een `z-index` op mijn hulpteksten, zodat de images niet over de tekst heen bewegen. Vervolgens ben ik verder gegaan met de sleepfunctie toevoegen. Ik heb eerder al eens een tooltip gemaakt en hierbij dus de muis bewegingen moeten traceren. Hierdoor kon ik hier en daar een beetje spieken over hoe ik dit het beste zou kunnen doen. Hieronder is het uiteindelijke resultaat te vinden van de drag functie met muis.

```js
anchor.addEventListener('mousedown', () => {
    anchor.addEventListener('mousemove', mouseMove);
});
anchor.addEventListener('mouseup', () => {
    anchor.removeEventListener('mousemove', mouseMove);
});

const mouseMove = e => {
    const xPosition = e.clientX;
    const yPosition = e.clientY;
    const maxWidth = window.innerWidth - 60;
    const maxHeight = window.innerHeight - 220;

    anchor.style.left = `${xPosition - 60}px`;
    anchor.style.top = `${yPosition - 220}px`;
}
```

Marijn had ook aangegeven dat hij nog edge detectie miste in mijn project. Edge detectie houdt in dat je ervoor zorgt dat de images niet uit het scherm kunnen verdwijnen, maar de rand als kader hebben. Hiervoor besloot ik een `if statement` te schrijven en deze in de functies te zetten voor muis en keyboard verplaatsing. Voor de muis functie kon ik de hele query voor de if statement samenvoegen. Helaas kon dit niet voor de keyboard functie. Hiervoor moest ik voor iedere individuele key een aparte if statement schrijven. Dit hield eigenlijk in dat ik de samengevoegde query in stukken moest hakken en ze per key moest meegeven. Hieronder zijn de vernieuwde functies te zien.

```js
const moveKeys = e => {
    const keyCode = e.keyCode;
    const xPosition = e.target.style.left.split('px')[0];
    const yPosition = e.target.style.top.split('px')[0];
    const maxWidth = window.innerWidth - 125;
    const maxHeight = window.innerHeight - 450;

    // On click 'H' or 'left arrow'
    if (keyCode === 37 || keyCode === 72) {
        if (xPosition > 10) {
            anchor.style.left = parseInt(anchor.style.left) - 15 + "px";
        }
    }
    // On click 'K' or 'top arrow'
    else if (keyCode === 38 || keyCode === 75) {
        if (yPosition > 5) {
            anchor.style.top = parseInt(anchor.style.top) - 15 + "px";
        }
    }
    // On click 'L' or 'right arrow'
    else if (keyCode === 39 || keyCode === 76) {
        if (xPosition < maxWidth) {
            anchor.style.left = parseInt(anchor.style.left) + 15 + "px";
        }
    }
    // On click 'J' or 'bottom arrow'
    else if (keyCode === 40 || keyCode === 74) {
        if (yPosition < maxHeight) {
            anchor.style.top = parseInt(anchor.style.top) + 15 + "px";
        }
    }
}

const mouseMove = e => {
    const xPosition = e.clientX;
    const yPosition = e.clientY;
    const maxWidth = window.innerWidth - 60;
    const maxHeight = window.innerHeight - 220;
    const edgeDetectionQuery = (xPosition < maxWidth && xPosition > 60) && (yPosition < window.innerHeight && yPosition < maxHeight && yPosition > 220)

    if (edgeDetectionQuery) {
        anchor.style.left = `${xPosition - 60}px`;
        anchor.style.top = `${yPosition - 220}px`;
    }
}
```

Nu alle functionaliteiten af zijn, leek het mij handig om nog wat structuur aan mijn code te brengen. Voor nu heb ik al mijn Javascript in één groot bestand geschreven. Dit is erg onoverzichtelijk, dus ik kies ervoor om het op te splitsen in modules. Ik splits al mijn variabelen in één bestand en importeer deze waar nodig. Vervolgens verplaats ik de functies voor het verplaatsen van mijn images met keys en muis ook naar een aparte file, genaamd `move-functions.js`. Tot slot verplaats ik ook de overige controls van mijn project (O en P voor tab, spatie voor thema's) naar een apart bestand, genaamd `key-controls.js`.

Nu is het alleen nog tijd om een doel aan de drag & drop toe te voegen. Voor nu kon Marijn de images alleen maar heen en weer verplaatsen. Hij had verder niet echt iets waar hij de images dan heen zou kunnen verplaatsen. Het lijkt mij leuk om te kunnen kijken wat voor boeken en biertjes Marijn leuk/lekker vindt. Hiervoor besluit ik een soort tijdlijn te maken met hierop waarderingen die passen bij het huidige thema. Bij het bier is dit dus op schaal van smaak en bij de boeken op hoe leuk het boek is.

Doordat ik nu met een tijdlijn werk, is het kader voor het verplaatsen van de images ook anders geworden. Voorheen had ik ervoor gezorgd dat de images over het gehele scherm verplaatst konden worden. Nu wil ik ervoor gaan zorgen dat dit alleen binnen het kader van de tijdlijn kan gebeuren. Ook wil ik dat het niet meer over de teksten kan worden verplaatst die bovenin het scherm staan. Doordat ik twee thema's heb die allebei verschillende formaten van images hebben, was het wat lastiger om de juiste afmetingen voor de kaders te bepalen. Uiteindelijk vind ik een manier waarmee ik de grootte van de afbeelding kan gebruiken bij het kader en stel ik het nieuwe kader in.

```js
const moveKeys = e => {
    const keyCode = e.keyCode;
    const xPosition = e.target.style.left.split('px')[0];
    const yPosition = e.target.style.top.split('px')[0];
    const maxWidth = window.innerWidth - e.target.clientWidth - 80;
    const maxHeight = window.innerHeight - e.target.clientHeight - 130;

    // On click 'H' or 'left arrow'
    if (keyCode === 37 || keyCode === 72) {
        if (xPosition > 80) {
            anchor.style.left = parseInt(anchor.style.left) - 15 + "px";
        }
    }
    // On click 'K' or 'top arrow'
    else if (keyCode === 38 || keyCode === 75) {
        if (yPosition > 180) {
            anchor.style.top = parseInt(anchor.style.top) - 15 + "px";
        }
    }
    // On click 'L' or 'right arrow'
    else if (keyCode === 39 || keyCode === 76) {
        if (xPosition < maxWidth) {
            anchor.style.left = parseInt(anchor.style.left) + 15 + "px";
        }
    }
    // On click 'J' or 'bottom arrow'
    else if (keyCode === 40 || keyCode === 74) {
        if (yPosition < maxHeight) {
            anchor.style.top = parseInt(anchor.style.top) + 15 + "px";
        }
    }
}

const mouseMove = e => {
    const xPosition = e.clientX;
    const yPosition = e.clientY;
    const minWidth = (e.target.clientWidth / 2) + 60;
    const maxWidth = window.innerWidth - (e.target.clientWidth / 2) - 65;
    const minHeight = (e.target.clientHeight / 2) + 170;
    const maxHeight = window.innerHeight - (e.target.clientHeight / 2) - 110;

    const edgeDetectionQuery = (xPosition < maxWidth && xPosition > minWidth) && (yPosition < maxHeight && yPosition > minHeight);

    if (edgeDetectionQuery) {
        anchor.style.left = `${xPosition - (e.target.clientWidth / 2)}px`;
        anchor.style.top = `${yPosition - (e.target.clientHeight / 2)}px`;
    }
}
```

Aangezien Marijn misschien niet alle boeken of biertjes heeft gelezen/gedronken, lijkt het mij logisch dat er ook een manier moet zijn om deze uit de lijst te verwijderen. Na kort nadenken over welke knop het beste zou passen, bedacht ik mij dat een logische knop hiervoor misschien wel de backspace knop zou zijn. Ik voeg de code toe dat wanneer er op backspace wordt geklikt, de image uit de website wordt verwijderd. Afhankelijk van welk thema hij op dat moment heeft geselecteerd, wordt dan vervolgens het actieve element uit de array en de browser verwijderd. Hieronder is de code hiervoor te zien.

```js
// On click 'backspace' (remove element)
if (keyCode === 8) {
    if (counterThemeSelector % 2 === 1 && arrayBookAnchors.length > 0) {
        arrayBookAnchors[counterTab].remove();
        arrayBookAnchors.splice(counterTab, 1);
        if (counterTab < 0) {
            counterTab = arrayBookAnchors.length - 1
        }
        if (counterTab === arrayBookAnchors.length) {
            counterTab = 0
        }
    }

    else if (counterThemeSelector % 2 === 0 && arrayBeerAnchors.length > 0) {
        arrayBeerAnchors[counterTab].remove();
        arrayBeerAnchors.splice(counterTab, 1);

        if (counterTab < 0) {
            counterTab = arrayBeerAnchors.length - 1
        }
        if (counterTab === arrayBeerAnchors.length) {
            counterTab = 0
        }
    }
}
```

Wat mij ook opvalt aan mijn project, is dat wanneer ik op een afbeelding klik en ik vervolgens met mijn pijltjes wil verplaatsen, de focus niet naar de geklikte image is verplaatst. Dit komt doordat ik gebruik maak van een counter om zo telkens de focus naar het volgende element in mijn array te verplaatsen. Deze counter wordt alleen aangepast wanneer er met de 'O' en 'P' toets door de elementen heen getabt wordt. Ik moet er dus voor zorgen dat na een klik op de images, de counter wordt aangepast, zodat de focus op dat actieve element komt. Doordat ik gebruik heb gemaakt van tabindex op mijn elementen, kan ik dit gebruiken om de counter zodoende aan te passen. Hieronder is te zien hoe ik dat doe.

```js
// Change counterTab to active anchor after click
anchors.forEach(anchor => {
    anchor.addEventListener('click', (e) => {
        counterTab = e.target.parentElement.tabIndex - 2;
    });
});
```

### Laatste prototype:

![Eindproduct bier thema](https://github.com/dannyfrelink/drag-drop/blob/main/public/images/readme/final-product-beer.png)
![Eindproduct boek thema](https://github.com/dannyfrelink/drag-drop/blob/main/public/images/readme/final-product-book.png)

### Test 3:

Bij de laatste test was het eigenlijk alleen de bedoeling om het eindresultaat te testen. Ik liet Marijn gewoon z'n eigen gang gaan, om te kijken of hij alles zelfstandig begreep. Ik had alle controls omschreven, dus hij kon zich gemakkelijk door de hele website navigeren. Ook was ik benieuwd of er nog bugs in mijn website te vinden waren. Om één of andere reden bleek dat wanneer hij de biertjes verwijderde, ook de boeken van de website verwijderd werden. Na het testen ging ik meteen aan de slag om dit probleem op te lossen, maar nadat ik dit op mijn laptop testte, was er echter niks aan de hand. Ik had dus niet iets wat ik verder kon verbeteren.

## Reflectie:

Aan het begin van dit project wist ik niet zo goed wat ik ervan moest verwachten. Wij kregen de opdracht, maar het maken van een concept vond ik erg lastig, aangezien ik nog geen idee had wie Marijn was. Na het eerste testmoment kreeg ik hier een beter beeld van en kon ik dan ook een stuk makkelijker aan de slag. Ik heb geprobeerd om het prototype zo gemakkelijk mogelijk voor Marijn te maken en deze aan te laten sluiten op zijn interesses.

Voor het tweede testmoment had ik zoveel mogelijk van de functionaliteiten afgemaakt, zodat ik goed kon testen hoe deze zouden bevallen. Veel van de functionaliteiten vielen goed in de smaak, maar Marijn kon uiteraard nog genoeg dingen vinden waar ik mee verder kon. Deze heb ik allemaal op een rijtje gezet en één voor één aangepast. Hierdoor kon ik met een volledig functionerend en afgerond prototype het laatste testmoment in. Het uiteindelijke prototype viel bij Marijn zeer goed in de smaak.

Al met al kijk ik tevreden terug op dit project. Ik heb veel geleerd over de dingen waar je op moet letten bij Human Centered Design. Wat ik het meeste meeneem, is dat je er niet altijd vanuit kan gaan dat de gebruiker jouw website ook daadwerkelijk op die manier het prettigst gebruikt. Dat soort aannames zijn niet handig om te maken. Hiervoor kan je veel beter een goede test uitvoeren.