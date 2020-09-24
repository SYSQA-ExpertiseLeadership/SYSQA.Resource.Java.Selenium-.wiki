# BrowserManager

De browser manager probeert het gebruik van de webbrowser een stukje eenvoudig te maken.

## Probleem

Het grootste probleem dat we hier mee op willen lossen is dat wanneer we in selenium een nieuw browser object aan maken

``` Csharp
var browser= new ChromeBrowser();
```
er altijd een nieuw browser window geopend wordt.

Soms willen we echter in twee verschillende klassen met dezelfde browser tab werken.

``` Csharp
var homepage = new HomePageObject();
homePage.GoToStore();
var store = new StorePageObject();
store.BuyItem()
```
Stel dat hierboven de __.BuyItem()__ en de __.GoToStore()__ methodes de browser proberen te gebruiken door een nieuwe aan te maken hebben we in plaats van één window die eerst naar de store gaat en dan iets koopt, twee windows. De eerste gaat naar de store en de tweede doet niets omdat hij de store niet kan vinden.

één oplossing is om de browser door te geven bij het aanmaken van de objecten

``` Csharp
var browser = new ChromeBrowser();
var homepage = new HomePageObject(browser);
homePage.GoToStore();
var store = new StorePageObject(browser);
store.BuyItem()
```
Dit kan heel goed op kleine schaal, maar ervaring leert dat wanneer je complexe structuur opzet dit snel vervelend kan worden. (plus het is veel extra code om te schrijven)

## De oplossing

De Browser manager lost dit op door als [statische klasse](https://www.geeksforgeeks.org/c-sharp-static-class/) één instantie van de browser manager te maken en die te geven aan iedereen die daar om vraagt.

``` Csharp
        public static IWebDriver Instance
        {
            get
            {
                if (_driver == null)
                {
                    _driver = new ChromeDriver();
                }
                return _driver;
            }
        }
```
Deze code zorgt er voor dat de eerste keer als iemand om een driver vraagt er een nieuwe aangemaakt wordt. Iedere volgende keer maken we geen nieuwe aan maar geven we de bestaande instantie door.

nu kan ik overal in mijn code met een regel controle krijgen over de huidige browser window. Zonder dat die doorgegeven hoeft te worden vanuit mijn test script.

``` csharp
var driver = BrowserManager.Instance
```

## TryFindElement
Je zou je af kunnen vragen waarom de BrowserManager ook een __TryFindElement__ methode heeft.
Deze is niet perse nodig maar vervangt een aanroep van
``` Csharp
DriverManager.Instance.TryFindElement()
```
met
``` Csharp
DriverManager.TryFindElement()
```
Het scheelt niet super veel, maar deze twee regels doen het zelfde en ik vind de tweede net iets leesbaarder.