# PageObjects

PageObjects zijn het belangrijkste deel van dit project en misschien wel het meest bekende design pattern in de testautomatisering.

Iedereen heeft een eigen smaak in hoe hij/zij de PageObjecten graag opzet, dus dit is ook zeker niet de enige manier om ze te doen. 

## Waarom meerdere bestanden

C# heeft het concept van [partial classes](https://www.geeksforgeeks.org/partial-classes-in-c-sharp/) wij gebruiken die functionaliteit in dit project om een hele duidelijke scheiding aan te brengen in de drie onderdelen van een PageObject.

* Operations - Alle acties die op deze pagina uitgevoerd kunnen worden
* Element - Alle selenium webelementen die we op deze pagina nodig hebben
* Properties - De eigenschappen van deze pagina

## Elements

Een aantal vragen die je op deze pagina zou kunnen hebben.

_Waarom zijn alle ellements private?_

Wij vinden dat de code in de tests leesbaar moet zijn ook voor mensen die geen kennis van selenium hebben.
Daarom doen we alle selenium specifieke code verstoppen in de PageObjects. Door de __IWebElement__ eigenschappen __private__ te maken voorkom je dat je stiekem toch elders in de code even iets selenium specifieks probeert te doen (even snel een .click() of even kijken of het element zichtbaar is).

Het dwingt je om alles wat je met een PageObject wil doen als een __operation__ of een __property__ te definiëren.

_Waarom niet __BrowserManager.TryFindElement(By.CssSelector(""))__ rechtstreeks gebruiken wanneer we die nodig hebben?_

Door alle elementen hier te zetten en die te gebruiken berijken we twee dingen.

Ten eerste hebben we altijd een overzicht van welke elementen op een pagina wel en niet gebruikt worden. zo kunnen we zien hoe complex het pageobject is en of die misschien opgebroken moet worden.

Ten tweede kunnen we zo de CCS selector makkelijk aanpassen wanneer dat nodig is. Nooit meer zoeken naar waar je dat element okalweer allemaal gebruikt had. Het staat op één plek en is met één aanpassing gepiept. 

## Properties

Een aantal vragen die je op deze pagina zou kunnen hebben.

_Is deze code niet overbodig? Het doet zo weinig_

Ja. soms wel, maar door het toch altijd zo te doen voorkom je dat je in de knoei komt wanneer je ingewikkeldere dingen gaat doen.

Stel bijvoorbeeld dat je de titel van een pagina wil weten maar de ccs selector verandert afhankelijk van of een knop wel of niet zichtbaar is.

Normaal zouden we op iedere plek waar we die titel nodig hebben logica moeten maken om te kijken of een knop zichtbaar is en dan de titel op de juiste plek zoeken.

Nu kunnen we die logica op één plek inbouwen en andere testers die misschien nog niet zo bekend zijn met deze pagina hoeven niet na te denken waar ze de titel kunnen vinden. zij doen simpelweg
``` csharp
pagina.Titel()
``` 
en zijn klaar.
Vaak zal het overkill lijken (en zijn) maar in de complexe situaties voorkomt het een hoop hoofdpijn.

Daarnaast helpt het om je PageObject echt te gaan zien als een beschrijving van wat en pagina kan en hoe het er uit ziet, in plaats van een object met wilkeurig aantal methodes.
