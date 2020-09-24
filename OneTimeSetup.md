# [OneTimeSetup](https://github.com/SYSQA-ExpertiseLeadership/SYSQA.Resource.CSharp.Selenium/blob/master/SYSQA.Resource.CSharp.Selenium/SYSQA.Resource.CSharp.Selenium/OneTimeSetup.cs)

Deze klasse dient voornamelijk als basis klasse voor al je andere test klassen.

Hier kun je alle elementen in stoppen die voor iedere test moeten gebeuren.

Denk bijvoorbeeld aan het starten van de browser en het afsluiten daarvan.

Misschien is er een database die voor iedere test schoon moet zijn. doe het hier.

Je kunt in iedere klasse met test dan van deze klasse laten over erven.

``` csharp
public class MijnTestKlasse : OneTimeSetup
{
// jou tests hier
}
```
Mijn advies zou zijn doe alles hier wat voor iedere test moet gebeuren maar je niet perse in je test case zou zetten, maar laat dat zo min mogelijk zijn.