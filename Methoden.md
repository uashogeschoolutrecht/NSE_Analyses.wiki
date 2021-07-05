## Algemene methoden
### Beschrijving data
Als brondata gebruiken we het openbare [NSE Benchmarkbestand 2021](https://www.studiekeuze123.nl/nse-instellingen/nationale-studenten-enquete-2021-resultaten-bekend) van de [Nationale Studenten Enquête voor Instellingen (NSE)](https://www.studiekeuze123.nl/nse-instellingen), zoals voorzien door studiekeuze123.nl. Voor deze jaarlijks terugkerende enquête zijn alle studenten die studeren aan een Nederlandse Hoger Onderwijs Instelling uitgenodigd en in het benchmarkbestand bevinden zich alle studenten die aan minstens 1 vraag hebben deelgenomen. 
> NB: In het jaar 2021 is de vragenlijst vernieuwd met kortere en/of andere vraagformuleringen. Hierdoor is er een trendbreuk met "oude" NSE vragen (afnamejaar 2018). 

De vragenlijst bestaat uit 57 vragen waarvan 55 met elk 5 Likertschaal antwoordmogelijkheden: 1-zeer ontevreden tot 5-zeer tevreden, waarbij antwoord 3 neutraal is. Eén vraag ("Hoe ervaar je de studiedruk?") heeft afwijkende Likertschaal antwoordmogelijkheden, namelijk: 1-veel te hoog tot 5-veel te laag, waarbij antwoord 3 'precies goed' is. Eén enkele vraag ("Heb je dit collegejaar begeleiding gehad?") bestaat uit twee antwoordmogelijkheden: 1-Ja/2-Nee. 

### Algemene exclusiecriteria
De volgende exclusiecriteria zijn gehanteerd:
* Alle studenten die studeren bij een universiteit (`SoortHo` = 2): deze zijn out-of-scope voor onze NSE analyses.
* De vraag "Heb je dit collegejaar begeleiding gehad?", omdat de antwoordmogelijkheden afwijken van de standaard Likertschaal. 

### Data opschoning
Het brondata benchmarkbestand is opgeschoond door bovenstaande exclusiecriteria hierop los te laten. Daarnaast zijn ook alle verschillende typen missende velden (waarden -1 t/m -9) vervangen door 'not available' (`NA`). Voor meer informatie over de verschillende typen missende velden, zie de door studiekeuze123 gepubliceerde Bestandsbeschrijving. 

## Data analyse
### Data selectie
Voor het uitvoeren van beschrijvende en aanvullende data analyse is herkenbaarheid van de cijfers het uitgangspunt. Met dit in het achterhoofd zijn voor de analyse van het NSE benchmarkbestand de volgende kolommen gebruikt in de data selectien:
* `Weegfactor`: Decimaal getal tussen 0 en 4 die de weging van een specifieke respondent (student) weergeeft gebaseerd op BrinActueel en CrohoActueel. Voor een uitgebreide uitleg over het nut van een weegfactor, zie [hier](https://github.com/uashogeschoolutrecht/NSE_Analyses/wiki/Methoden-weegfactor-&-normalisatie).
* `BrinNaamActueel`: Naam van de instelling zoals nu op dit moment in gebruik is. 
* `CrohoActueel`: Naam van de opleiding zoals nu op dit moment in gebruik is. 
* `BaMa`: Het type hoger onderwijs (1 = Bachelor, 2 = Master, 3 = Associate Degree)
* `Opleidingsvorm3`: De vorm/variant van een opleiding (1 = voltijd, 2 = deeltijd, 3 = duaal) 
* Alle NSE vragenlijst kolommen (d.w.z. kolom 28 t/m kolom 84) met in elke kolom een getal 1, 2, 3, 4 of 5.

### Benchmarks
Voor de Hogeschool Utrecht zijn twee verschillende vergelijkingsgroepen (benchmark) gedefinieerd:
1. Randstand 6 grootste Hogescholen (R6). Dit zijn de volgende instellingen: Hogeschool van Amsterdam, De Haagse Hogeschool, Hogeschool INHOLLAND, Hogeschool Leiden en Hogeschool Rotterdam. 
2. Alle hoger onderwijs instellingen.
> Let op: beiden benchmark-groepen zijn zonder de Hogeschool Utrecht (hiermee wordt natuurlijk vergeleken!). 

### Granulariteit
Om te voldoen aan alle verschillende business vragen vanuit de Hogeschool is besloten om over verschillende dwarsdoorsnedes deze data analyse uit te voeren. De verschillende dwarsdoorsnedes (d.w.z. niveaus van granulariteit) zijn: hoger onderwijstype, vorm en croho. Het hoogste granulariteit niveau is daarmee dus een instelling in zijn totaliteit (alle croho's samen) voor alle typen hogen onderwijs en alle vormen. De laagste granulariteit is 1 croho, voor 1 type onderwijs 1 vorm. 

### Verzamelen analyse data
Voor elke dwarsdoorsnede _[bijv. CrohoNaamActueel = B HBO-ICT, Opleidingsvorm3 = 1, BaMa = 1, Vraag = 'DOCENTEN_01']_  wordt een tweetal stappen doorlopen om de data bij elkaar te verzamelen, ter voorbereiding van de volgende analyse-stappen. Deze data-verzamel stappen zijn:
1. Bij elkaar zoeken van data voor elke vergelijkingsgroep. De vergelijkingsgroepen zijn in het geval van de Hogeschool Utrecht 3 groepen, namelijk één groep voor HU-studenten, en twee groepen voor de benchmarks, d.w.z. R6-studenten en studenten van alle hogescholen). Dit gebeurt op basis van de gewenste dwarsdoorsnede. In het voorbeeld _[bijv. CrohoNaamActueel = B HBO-ICT, Opleidingsvorm3 = 1, BaMa = 1, Vraag = 'DOCENTEN_01']_ wordt dus voor de HU-studenten groep de data van alle studenten bij elkaar gevonden die aan deze specifieke criteria voldoen, en ook een antwoord hebben gegeven op deze specifieke vraag (DOCENTEN_01). Voor de vergelijkingsgroep R6 gaan we dus op zoek naar alle studenten die deze specifieke opleiding B HBO-ICT doen, in voltijd (Opleidingsvorm3 = 1) en in de bachelorfase zitten, binnen de R6 hogescholen (mits die deze opleiding aanbieden), én een antwoord hebben gegeven op de vraag DOCENTEN_01. Hetzelfde gebeurt voor de vergelijkingsgroep AL, maar dan worden alle hogescholen geïncludeerd. 
2. Bepalen bijbehorende weegfactoren voor elke groep: voor elke groep studenten die we in de bovenstaande groep data bij elkaar hebben gevonden zoeken we ook de weegfactor op. 

### Beschrijvende data analyse
Voor elke hierboven beschreven dwarsdoorsnede _[bijv. CrohoNaamActueel = B HBO-ICT, Opleidingsvorm3 = 1, BaMa = 1, Vraag = 'DOCENTEN_01']_ wordt nu in een drietal stappen beschrijvende statistieken berekend:
1. Berekenen groepsgrootte (N) per groep. Voor elk van de drie groepen (HU, R6, AL) behorende bij de dwarsdoorsnede wordt het aantal studenten dat een antwoord heeft gegeven op de vraag geteld. 
Let op: wij tellen hier de ongewogen N, maar de gewogen N is gelijk aan ongewogen N, want hier is voor genormaliseerd! Zie ook [Weegfactor & Normalisatie]
2. Berekenen gemiddelden 
3. Berekenen verschil in gemiddelden tussen HU en R6, en HU en AL. Dit heet de delta.


5. Als aan de juiste criteria voldaan wordt, dan wordt de HU groep vergeleken met de R6 groep via een onafhankelijke en gewogen Welch t-Test met bootstrapping. Daarnaast wordt de HU groep via deze zelfde test ook vergeleken met de AL groep.

Uitleg weegfactor > [Weegfactor & Normalisatie](https://github.com/uashogeschoolutrecht/NSE_Analyses/wiki/Methoden-weegfactor-&-normalisatie)
Berekenen gewogen gemiddelden
Berekenen N ((https://github.com/uashogeschoolutrecht/NSE_Analyses/wiki/Methoden-weegfactor-&-normalisatie) voor een verdiepende uitleg hierover. 

### Significantie toetsing
Significantie toetsing is in de basis het vergelijken van twee groepen met elkaar, en berekenen of er een verschil bestaat tussen de groepsgemiddelden. De basis hypothese (H0) die gebruikt is, is: "Zijn de gemiddelden van de twee groepen gelijk aan elkaar"? Het vergelijken van groepen is altijd een groep met studenten die studeren aan de HU (de HU-groep) met een vergelijkingsgroep (benchmark). Er zijn twee verschillende benchmarks gebruikt, namelijk:
Aanname dat Likertdata semi-normaal verdeeld is. 

Aangeven dat er geen vergelijking wordt gedaan met vorige NSE jaarscores, dit vanwege de trendbreuk. 

Type t-Test: onafhankelijke Welch gewogen inclusief bootstrapping
Correctie voor multiple testing via FDR-variant Benjamini-Yekutieli (BY) 
Omgaan met performance problematiek

Alpha van 0.05 (5%). 

## Prioriteitenmatrix
Is nog in ontwikkeling; methoden zijn nog niet definitief.

## Technische details
Alle bovenstaande stappen zijn uitgevoerd in [R](https://www.r-project.org/), versie 4.0.5, binnen RStudio 1.4.1106. Berekeningen zijn gedraaid op de  [online onderzoeksomgeving van de Hogeschool Utrecht](https://datascience.hu.nl/): de High Performance Cloud (HPC) omgeving gehost door SURFsara. 