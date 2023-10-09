## Algemene methoden
### Beschrijving data
Als brondata gebruiken we de openbare [NSE Benchmarkbestanden 2021 en 2022](https://www.studiekeuze123.nl/nse-afnemers/resultaten-nationale-studenten-enquete-2022) van de [Nationale Studenten Enquête voor Instellingen (NSE)](https://www.studiekeuze123.nl/nse-instellingen), zoals voorzien door studiekeuze123.nl. Deze benchmark ontvangen wij in het bestandstype .sav en voordat we starten met analyse zetten wij dit bestandstype via SPSS om naar csv. Voor deze jaarlijks terugkerende enquête zijn alle studenten die studeren aan een Nederlandse Hoger Onderwijs Instelling uitgenodigd en in het benchmarkbestand bevinden zich alle studenten die aan minstens 1 vraag hebben deelgenomen. 
> NB: In het jaar 2021 is de vragenlijst vernieuwd met kortere en/of andere vraagformuleringen. Hierdoor is er een trendbreuk met voorgaande jaren en includeren we alléén data met ingang van 2021. 

De vragenlijst bestaat uit 57 vragen waarvan 55 met elk 5 Likertschaal antwoordmogelijkheden: 1-zeer ontevreden tot 5-zeer tevreden, waarbij antwoord 3 neutraal is. Eén vraag ("Hoe ervaar je de studiedruk?") heeft afwijkende Likertschaal antwoordmogelijkheden, namelijk: 1-veel te hoog tot 5-veel te laag, waarbij antwoord 3 'precies goed' is. Eén enkele vraag ("Heb je dit collegejaar begeleiding gehad?") bestaat uit twee antwoordmogelijkheden: 1-Ja/2-Nee. 

### Algemene exclusiecriteria
Als eerste stap na het inladen van de data zijn de volgende exclusiecriteria zijn gehanteerd:
* Alle studenten die studeren bij een universiteit (`SoortHo` = 2): deze zijn out-of-scope voor onze NSE analyses.
* De vraag "Heb je dit collegejaar begeleiding gehad?", omdat de antwoordmogelijkheden afwijken van de standaard Likertschaal. 

### Data opschoning
Het brondata benchmarkbestand is opgeschoond door bovenstaande exclusiecriteria hierop los te laten. Daarnaast zijn ook alle verschillende typen missende velden (waarden -1 t/m -9) vervangen door 'not available' ([`NA`](https://www.statmethods.net/input/missingdata.html)). Voor meer informatie over de verschillende typen missende velden, zie de door studiekeuze123 gepubliceerde Bestandsbeschrijving. 

## Data selectie
Voor het uitvoeren van beschrijvende en aanvullende data analyse is herkenbaarheid van de cijfers het uitgangspunt. Met dit in het achterhoofd zijn voor de analyse van het NSE benchmarkbestand de volgende kolommen gebruikt in de data selectie:
* `Weegfactor`: Decimaal getal tussen 0 en 4 die de weging van een specifieke respondent (student) weergeeft gebaseerd op BrinActueel en CrohoActueel. Voor een uitgebreide uitleg over het nut van een weegfactor, zie [hier](https://github.com/uashogeschoolutrecht/NSE_Analyses/wiki/Methoden-weegfactor-&-normalisatie).
* `BrinNaamActueel`: Naam van de instelling zoals nu op dit moment in gebruik is. 
* `CrohoActueel`: Naam van de opleiding zoals nu op dit moment in gebruik is. 
* `BaMa`: Het type hoger onderwijs (1 = Bachelor, 2 = Master, 3 = Associate Degree)
* `Opleidingsvorm3`: De vorm/variant van een opleiding (1 = voltijd, 2 = deeltijd, 3 = duaal) 
* Alle NSE vragenlijst kolommen (d.w.z. kolom 28 t/m kolom 84) met in elke kolom een getal 1, 2, 3, 4 of 5.

### Benchmarks
Voor de Hogeschool Utrecht zijn twee verschillende vergelijkingsgroepen (benchmark) gedefinieerd:
1. Randstand 6 grootste Hogescholen (R6). Dit zijn de volgende instellingen: Hogeschool van Amsterdam, De Haagse Hogeschool, Hogeschool INHOLLAND, Hogeschool Leiden en Hogeschool Rotterdam. 
2. Alle hoger onderwijs instellingen (AL)
> Let op: deze beiden benchmark-groepen zijn zonder de Hogeschool Utrecht (hiermee wordt natuurlijk vergeleken!). 
3. Alleen de HU zelf (interne vergelijking met vorig jaar, T1)

### Granulariteit
Om te voldoen aan alle verschillende business vragen vanuit de Hogeschool is besloten om over verschillende dwarsdoorsnedes deze data analyse uit te voeren. De verschillende dwarsdoorsnedes (d.w.z. niveaus van granulariteit) zijn: hoger onderwijstype, vorm en croho. Het hoogste granulariteit niveau is daarmee dus een instelling in zijn totaliteit (alle croho's samen) voor alle typen hogen onderwijs en alle vormen. De laagste granulariteit is 1 croho, voor 1 type onderwijs en 1 vorm. 

##Significantie toetsing
### Verzamelen analyse data
Voor elke dwarsdoorsnede _[bijv. CrohoNaamActueel = B HBO-ICT, Opleidingsvorm3 = 1, BaMa = 1, Vraag = 'DOCENTEN_01']_  wordt een tweetal stappen doorlopen om de data bij elkaar te verzamelen, ter voorbereiding van de volgende analyse-stappen. Deze data-verzamel stappen zijn:
1. Bij elkaar zoeken van data voor elke vergelijkingsgroep. De vergelijkingsgroepen zijn 4 verschillende groepen, namelijk één groep voor HU-studenten van huidig jaar, twee groepen voor de externe benchmarks, d.w.z. R6-studenten en studenten van alle hogescholen), en één groep voor HU-studenten van het vorige jaar. Dit gebeurt op basis van de gewenste dwarsdoorsnede. In het voorbeeld _[bijv. CrohoNaamActueel = B HBO-ICT, Opleidingsvorm3 = 1, BaMa = 1, Vraag = 'DOCENTEN_01']_ wordt dus voor de HU-studenten groep de data van alle studenten bij elkaar gevonden die aan deze specifieke criteria voldoen, en ook een antwoord hebben gegeven op deze specifieke vraag (DOCENTEN_01) in het huidige jaar. Voor de vergelijkingsgroep R6 gaan we dus op zoek naar alle studenten die deze specifieke opleiding B HBO-ICT doen, in voltijd (Opleidingsvorm3 = 1) en in de bachelorfase zitten, binnen de R6 hogescholen (mits die deze opleiding aanbieden), én een antwoord hebben gegeven op de vraag DOCENTEN_01 in het huidige jaar. Hetzelfde gebeurt voor de vergelijkingsgroep AL, maar dan worden alle hogescholen geïncludeerd. Voor vergelijkingsgroep HU-studenten van het vorige jaar vinden we alle studenten bij elkaar die aan de specifieke dwarsdoorsnede voldoen, en ook een antwoord hebben gegeven op deze specifieke vraag (DOCENTEN_01) in het vorige jaar. 
2. Bepalen bijbehorende weegfactoren voor elke groep: voor elke groep studenten die we in de bovenstaande groep data bij elkaar hebben gevonden zoeken we ook de weegfactor op. 

### Beschrijvende data analyse
Voor elke hierboven beschreven dwarsdoorsnede _[bijv. CrohoNaamActueel = B HBO-ICT, Opleidingsvorm3 = 1, BaMa = 1, Vraag = 'DOCENTEN_01', Jaar = 2022]_ wordt nu in een drietal stappen beschrijvende statistieken berekend:
1. Berekenen groepsgrootte (N) per groep. Voor elk van de vier groepen (HU, R6, AL, T1) behorende bij de dwarsdoorsnede wordt het aantal studenten dat een antwoord heeft gegeven op de vraag geteld. 
Let op: wij tellen hier de ongewogen N, maar de gewogen N is gelijk aan ongewogen N, want hier is voor genormaliseerd! Zie ook [Weegfactor & Normalisatie]
2. Berekenen gemiddelden. Voor elke groep wordt met behulp van de R functie [`weighted_mean`](https://www.rdocumentation.org/packages/stats/versions/3.6.2/topics/weighted.mean) het gewogen gemiddelde voor elke groep (HU, R6, AL) berekend. Deze functie normaliseert de meegegeven gewichten per groep op een gemiddelde van 1. 
3. Berekenen verschil in gemiddelden (delta) tussen HU en R6, HU en AL, en HU en T1. Dit is simpelweg het aftrekken van de bij punt 2 berekende gemiddelden van elkaar: HU - R6, HU - AL en HU - T1. 
Met bovenstaande beschrijvende waarden weten we voor elke dwarsdoorsnede het gemiddelde per groep. In de hierboven gebruikte dwarsdoorsnede van _[bijv. CrohoNaamActueel = B HBO-ICT, Opleidingsvorm3 = 1, BaMa = 1, Vraag = 'DOCENTEN_01']_ vinden we bijvoorbeeld dat het gewogen gemiddelde voor de HU groep 3.78 is (met N = 623 studenten), en die van de R6 is 3.27 (met N = 1341 studenten). De delta HU-R6 is daarmee 3.78 - 3.27 = 0.51. 
Voor de tweede benchmark, de AL groep, is het gewogen gemiddelde 3.54 (met een N = 4720 studenten), en de delta is 0.24. Het gemiddelde gegeven antwoord van studenten op de Hogeschool Utrecht aan de bachelor opleiding HBO-ICT (voltijd) op de stellingsvraag "De docenten zijn betrokken bij de studenten" is dus 3.78, en deze lijkt op het oog hoger dan zowel studenten aan de vergelijkbare opleiding in de grote randstad hogescholen (3.27) als in alle hogescholen (3.54). 
> Let op dat op dit moment alleen beschreven kan worden wat er gevonden is. Conclusies kunnen hier nog niet aan verbonden worden, want de verschillen tussen deze groepen kunnen ook gebaseerd zijn op toeval. Om dit te bepalen dient een significantie toetsing uitgevoerd te worden. 

### Significantie toetsing
Significantie toetsing is in de basis het vergelijken van twee groepen met elkaar, en berekenen of er een statistisch verschil bestaat tussen de groepsgemiddelden. De basis hypothese (H0) die gebruikt is, is: "Zijn de gemiddelden van de twee groepen gelijk aan elkaar"? Om dit te vergelijken is een een onafhankelijke en gewogen Welch t-Test met bootstrapping gebruikt via de functie [`wtd.t.test`](https://www.rdocumentation.org/packages/weights/versions/1.0.4/topics/wtd.t.test). De criteria voor deze specifieke t-Test zijn:
* Normaal verdeelde data: met Likert data wordt niet strikt genomen niet aan voldaan en door het gebruik van een parametrische toets (Welch t-Test) zou dit tot vals positieve uitkomsten kunnen leiden. Echter leidt het gebruik van een parametrische toets ten opzicht van non-parametrisch (bijv. Mann-Whitney-Wilcoxon) niet tot andere resultaten ([bron](https://scholarworks.umass.edu/pare/vol15/iss1/11/)). 
* Ten minste N > 5 in elk van de vergelijkingsgroepen. Een kleinere groepsgrootte is theoretisch mogelijk, maar dit heeft geen enkele statistische relevantie.
* Gewichten zijn vragenlijstgewichten die corrigeren voor responspercentage verschillen. De bootstrapping methode neemt deze type gewichten in beschouwing. 

Daarnaast hanteren wij opnieuw normalisatie van de weegfactorgemiddelden per groep. Dit kan via de parameter `mean1 = TRUE` van de [`wtd.t.test`](https://www.rdocumentation.org/packages/weights/versions/1.0.4/topics/wtd.t.test) functie. Voor een compleet overzicht van alle parameter-waarden, zie het R Significantie berekening notebook ([hier](https://github.com/uashogeschoolutrecht/NSE_Analyses)). 

Voor elke dwarsdoorsnede waarvoor aan de bovenstaande criteria voldaan wordt, wordt de HU groep vergeleken met de R6 groep middels de t-Test en wordt de p waarde genoteerd. Daarnaast wordt de HU groep via deze zelfde test ook vergeleken met de AL groep en met de T1 groep. De p waarde geeft de waarschijnlijkheid weer dat de nulhypothese (H0) correct is. In andere woorden: als p = 0.40, dan is de waarschijnlijkheid dat twee groepen statistisch gezien gelijk aan elkaar zijn 0.40. Elk verschil wat je toch observeert tussen deze twee groepsgemiddelden is toevallig. 

Op het niveau van 1 croho-vorm-typeHO combinatie (een dwarsdoorsnede op de laagste granulariteit) worden in totaal voor 56 NSE vragen getoetst. Deze toetsing wordt gedaan voor drie verschillende benchmarks. Op het niveau van 1 croho-vorm-typeHO combinatie zijn er dus 56 x 3 = 168 nulhypotheses die getest worden (sommige middels deel-vragen), namelijk voor elk van deze NSE vragen is de nul-hypothese: "Het gemiddelde antwoord van HU studenten voor deze vraag is gelijk aan die van de benchmark groep studenten". Daarnaast wordt dit voor elke croho-vorm-typeHO combinatie uitgevoerd, resulterende in een zeer hoog aantal significantie toetsen. 

Het multiple testing probleem ontstaat doordat alle testen door 1 onderzoeksgroep wordt uitgevoerd, en niet bij de eindgebruiker ligt (de opleidingsmanagers). Op basis hiervan hebben wij besloten dat het niveau waarop gecorrigeerd moet worden voor multiple testing is op de kleinste granulariteit, namelijk: croho-vorm-typeHO combinatie. De argumentatie hiervoor is dat de voornamelijke doelgroep de opleidingsmanagers (croho) zijn; het is dus alsof elke opleidingsmanager (d.w.z. op niveau croho, waarbij vorm en typeHO al vastliggen) zijn eigen significantie-toetsing doet.

Correctie voor deze multiple-testing vindt plaats via de
[Benjamini-Hochberg FDR
correctie](https://en.wikipedia.org/wiki/False_discovery_rate#Benjamini%E2%80%93Hochberg_procedure), en dan de Benjamini-Yekutieli (BY) variant. Deze variant controleert ook
voor testen die mogelijk positief met elkaar gecorrigeerd zijn
(bijvoorbeeld de verschillende docent-deelvragen). Zie ook
[hier](https://projecteuclid.org/journals/annals-of-statistics/volume-29/issue-4/The-control-of-the-false-discovery-rate-in-multiple-testing/10.1214/aos/1013699998.full#:~:text=Abstract,many%20applied%20multiple%20testing%20problems.&text=For%20all%20other%20forms%20of,controls%20the%20false%20discovery%20rate.)

Uiteindelijk worden gecorrigeerde p waarden, gemiddelden en N per groep, en delta per dwarsdoorsnede weggeschreven in een .csv bestand. De uiteindelijke resultaatwaarden worden in ons interne HU netwerk weergeven in rapportages, waarbij een alpha van 0.05 (5%) wordt gehanteerd op de gecorrigeerde p waarden om significante verschillen te benadrukken.

## Prioriteitenmatrix
Een prioriteitenmatrix is een manier van weergave waarin je in één oogopslag de thema's die prioriteit hebben kunt onderscheiden van thema's met minder prioriteit. Het is een matrix omdat thema's over twee assen (horizontale x-as en verticale y-as) worden weergegeven. De prioriteitenmatrix voor de NSE  is opgebouwd uit twee verschillende getallen per themavraag: (1) **verschil score** en (2) **relatieve bijdrage**. Op basis van deze twee waarden wordt de plek van een NSE vraag in de matrix bepaald. Bijvoorbeeld voor alle croho's samen (HU totaal) ziet de prioriteitenmatrix er als volgt uit:
![Voorbeeld prioriteitenmatrix](https://github.com/uashogeschoolutrecht/NSE_Analyses/blob/main/Voorbeeld_prioriteitenmatrix_HU_totaal.png)

Doordat de themavragen zich over twee assen verdelen zijn er vier kwadranten te onderscheiden waarin de thema's zich kunnen bevinden:
### 1. PROFILEREN
In dit kwadrant heeft een themavraag een positieve **verschil score** en een hoge **relatieve bijdrage**. Hiermee is dit thema een onderwerp waarop de geselecteerde CROHO zich profileert (de CROHO is op dit thema een voorbeeld voor vergelijkbare instelling met dezelfde opleiding). Kortom: het thema is van groot belang voor de tevredenheid van studenten, en tegelijkertijd wordt dit thema hoog gewaardeerd. 
### 2. BEWAKEN
In dit kwadrant heeft een themavraag een positieve **verschil score** en een lage **relatieve bijdrage**. Dit thema is dus van minder belang voor de algemene tevredenheid van een student: het is dus zaak dit te bewaken, maar prioriteit is hierop niet nodig. 
### 3. VERBETEREN
In dit kwadrant heeft een themavraag een negatieve **verschil score** en een lage **relatieve bijdrage**. Dit thema wordt dus slechter beoordeeld dan vergelijkbare opleidingen binnen de R6, maar tegelijkertijd draagt dit thema op dit moment weinig bij aan de algemene tevredenheid van de student. Het is daarmee wel belangrijk om te verbeteren, maar heeft geen prioriteit. 
### 4. AANPAKKEN
In dit kwadrant heeft een themavraag zowel een negatieve **verschil score** als een hoge **relatieve bijdrage**. Hiermee is dit een thema waarvoor direct aanpakken wordt geadviseerd (hoge prioriteit!): er is eenvoudig verbetering mogelijk (want vergelijkbare opleidingen uit de R6 worden beter beoordeeld op dit thema) en tegelijkertijd heeft dit thema veel impact voor de algemene tevredenheid van een student. 

Om de prioriteitenmatrix te kunnen opstellen worden zoals gezegd twee meetwaarden gebruikt. Dit zijn de verschil score en de relatieve bijdrage:
De **verschil score** van een vraag is de gemiddelde gewogen score gegeven door HU studenten minus de gemiddelde score gegeven door studenten van dezelfde CROHO(s) aan instellingen binnen de R6. Om te corrigeren voor responsverschillen tussen croho's is de weegfactor meegenomen om het gewogen gemiddelde te bepalen, net zoals in de significantie-berekeningen is gedaan.  

De **relatieve bijdrage** van een vraag is mate waarin de themavraag bijdraagt aan de voorspelde vraag (in dit geval: "Hoe tevreden ben jij met je opleiding in het algemeen?"). Statistisch gezien is het de relatieve (%) bijdrage aan de R^2 van het voorspellingsmodel, waarbij je de voorspelde vraag Y probeert te modelleren met een aantal voorspellende vragen X. 

Hier een voorbeeld:

> Stel je hebt 6 vragen geselecteerd en probeert op basis van respons op die vragen de vraag te voorspellen "Hoe tevreden ben jij met je opleiding in het algemeen?". Stel het model (in dit geval: multiple lineaire regressie) geeft een R^2 = 0.60, dan betekent dit dat 60^% van de variantie die optreedt voor de vraag "Hoe tevreden ben jij met je opleiding in het algemeen?" verklaard kan worden door de 6 vragen in het model. Stel dat 1 van die vragen dan een relatieve bijdrage (%) = 20. Dan betekent dat 20% van die R^2 = 0.60 wordt bijgedragen door deze vraag. Vragen met een hogere relatieve bijdragen, hebben dus meer invloed op de uitkomstmaat. Kanttekening hierbij is, dat als de R^2 voor het model laag is, dat er waarschijnlijk belangrijke variabelen (d.w.z. vragen) ontbreken in het model. 

In deze analyse is de rwa methode gebruikt om de relatieve bijdrage per vraag te berekenen. Deze wordt verderop verder toegelicht.

### Data selectie
Voor de prioriteitenmatrix zullen de volgende vragen als uitkomst- en voorspellende variabelen gebruikt worden:

Uitkomst variabele: 
* TEVREDENHEIDALGEMEEN_01 ("Hoe tevreden ben jij met je opleiding in het algemeen?")

Voorspellende variabelen: 
* TEVREDENHEIDALGEMEEN_02 ("Hoe tevreden ben je over de volgende aspecten van je opleiding? De inhoud van de opleiding"), 
* TEVREDENHEIDALGEMEEN_03 ("Hoe tevreden ben je over de volgende aspecten van je opleiding? De verworven algemene vaardigheden binnen je opleiding"), 
* TEVREDENHEIDALGEMEEN_06 ("Hoe tevreden ben je over de volgende aspecten van je opleiding? De docenten van de opleiding"), 
* TEVREDENHEIDALGEMEEN_07 ("Hoe tevreden ben je over de volgende aspecten van je opleiding? De informatie vanuit je opleiding"), 
* TEVREDENHEIDALGEMEEN_08 ("Hoe tevreden ben je over de volgende aspecten van je opleiding? De studiefaciliteiten van je opleiding"), 
* TEVREDENHEIDALGEMEEN_09 ("Hoe tevreden ben je over de volgende aspecten van je opleiding? Toetsing en beoordeling"), 
* TEVREDENHEIDALGEMEEN_10 ("Hoe tevreden ben je over de volgende aspecten van je opleiding? De studeerbaarheid van je opleiding") , 
* TEVREDENHEIDALGEMEEN_12 ("Hoe tevreden ben je over de volgende aspecten van je opleiding? De sfeer van je opleiding")

Deze specifieke vragen als uitkomst en voorspellende variabelen zijn in overleg met stakeholders van de HU Dienst OO&S besloten. Vraag TEVREDENHEIDALGEMEEN_01 wordt traditioneel gezien als uitkomst-maat en is daarom ook nu als uitkomst variabele genomen. Vraag TEVREDENHEIDALGEMEEN_02  t/m TEVREDENHEIDALGEMEEN_12 zijn algemene themavragen (detailvragen zijn voor nu out-of-scope), waarbij vragen 04, 05 en 11 afvallen omdat zij slechts aan een deel van de studenten gesteld zijn. De gebruikte rwa methode kan namelijk niet omgaan met studenten die sommige vragen niet hebben ingevuld, dus als we vragen 04, 05 en/of vraag 11 mee zouden nemen zou het totaal aantal respondenten die meegenomen kunnen worden voor berekening van de prioriteitenmatrix veel kleiner zijn.

### Exclusie criteria & data bewerking
Voor de berekening van de relatieve bijdrage via de rwa methode worden alleen studenten van de Hogeschool Utrecht worden gebruikt in de data analyse. Voor de verschil score HU - R6 voor elke vraag wordt de al eerder berekende delta uit de Beschrijvende Data Analyse gebruikt (deze is tijdens het project 'Significantie toetsing' berekend en wordt hier herbruikt). 

Studenten met onvolledige responses op de uitkomst en voorspellende variabelen worden uit de data weggelaten.
> RWA (zie uitleg verderop voor de keuze en uitleg van het RWA model) accepteert alleen 'volledige regels' (complete cases), dus een filtering is nodig waarbij studenten één of meerdere vragen niet beantwoord hebben die wél gebruikt worden in de RWA weggefilterd worden. Een andere optie is om 'missing values' op te vullen met de gemiddelde waarde, maar voor nu is hier niet voor gekozen. Het wegfilteren van studenten die deels missing responses hebben leidt tot het wegvallen van ongeveer 4% van de respondentdata. 

Dwarsdoorsnedes waarbij de responsgroep kleiner is dan 10 studenten worden geëxcludeerd in rwa berekening en ook de uiteindelijke visualisatie van de prioriteitenmatrix. Deze N < 10 is arbitrair, en eigenlijk is er voor het berekenen van correlaties geen minimum N behalve dat er minstens 2 observaties nodig zijn (volgens de definitie van wat een correlatie is). Een statistisch maat voor exclusie zou mogelijk kunnen zijn op basis van de R^2 voor elke dwarsdoorsnede. De R^2 is een maat voor hoe goed een statistisch model de data kan beschrijven. Een lage R^2 betekent dat er onderdelen (en in het geval van de prioriteitenmatrix: themavragen) ontbreken om de uitkomstmaat te voorspellen (lees: de tevredenheid van de student te voorspellen). Wat een hoge of lage R^2 precies is, en wanneer dit nog nuttige informatie oplevert is onderwerp voor toekomstig onderzoek. 

Om de weegfactor mee te kunnen nemen in de rwa berekening en resulterende relatieve bijdrage wordt de respondentdata vermeerderd met behulp van de weegfactor. Een andere methode is mogelijk efficiënter maar is bij het onderzoeksteam niet bekend. Het gebruiken van de weegfactor en het vermeerderen van data werkt als volgt:
De weegfactor die bij het benchmarkbestand wordt meegeleverd corrigeert voor verschillen in responspercentages tussen crohos en instelling. De weegfactor is hiermee een frequentietelling, d.w.z.: hoe vaak moet ik de betreffende meting meetellen, en heeft in deze HU dataset een waarde tussen 0.450 en 3.386. Om deze weegfactor correct in correlatie (rwa)-berekeningen mee te nemen is het nodig de dataset te herschalen met een factor 1000. Door te herschalen via een factor 1000 (d.w.z. een weegfactor van 0.450 wordt 450, en 3.386 wordt 3386) is het mogelijk om de oorspronkelijke dataset opnieuw op te bouwen waarin observaties worden vermeerderd met deze herschaalde weegfactor. Eén geënquêteerde student met een herschaalde weegfactor 450 komt dan in de herschaalde data 450 maal voor, enzovoorts.

### De rwa methode
De relative weight analysis (rwa) is een manier om in een multiple lineaire regressie de mate waarin elke variabele bijdraagt aan de voorspelde waarde uit te drukken in een gewicht. Als de voorspellende variabelen niet gecorreleerd zijn aan elkaar is een rwa niet nodig: in dat geval reken je simpelweg voor elke voorspellende variabelen met de voorspelde variabele de correlatie uit. Deze correlaties kun je dan omrekenen naar een relatieve bijdrage per voorspellende variabele. Echter, zodra er sprake is van [multicollineariteit](https://en.wikipedia.org/wiki/Multicollinearity) (correlaties tussen voorspellende variabelen) is deze methode niet betrouwbaar en dus onbruikbaar ([bron](https://www.researchgate.net/publication/220030359_A_Heuristic_Method_for_Estimating_the_Relative_Weight_of_Predictor_Variables_in_Multiple_Regression. )). 

Uit exploratieve analyses op onze respondentdata blijkt dat er inderdaad sprake is van multicollineariteit tussen de verschillende voorspellende variabelen, en deze vragen zijn dus niet onafhankelijk van elkaar. Dit maakt het toepassen en interpreteren van een 'standaard' statistisch model (bijv. multiple regressie) ingewikkeld.

In dit geval biedt een Relative Weight Analysis (RWA) uitkomst. In een rwa is namelijk een tussenstap ingebouwd waarin de set voorspellende variabelen omgerekend wordt naar [orthogonale](https://nl.wikipedia.org/wiki/Orthogonaal) variabelen. Dit is handig, want orthogonale variabelen zijn per definitie niet gecorreleerd. Een RWA is een model waarin voor een set aan voorspellende variabelen wordt berekend wat hun relatieve bijdrage is aan een uitkomst variabele. Deze bijdrage wordt uitgedrukt in een gewicht (tussen 0 en 1) die inhoudt in welke mate de voorspellende variabele bijdraagt aan de variantie in de uitkomst variabele. Omdat in de RWA methode de voorspellende variabelen worden getransformeerd tot onafhankelijk van elkaar, is vooraf geen eis
van onafhankelijke voorspellende variabelen.

Technisch gezien zijn dit de volgende stappen:
1. Kies welke variabele Y je wilt voorspellen, en welke variabelen X de voorspellenden zullen zijn. 
2. Selecteer de juiste data (eventueel met weging indien nodig)
3. Bereken bijdrage per variabele via de rwa functie, dit zijn specifiek de volgende stappen:
    * Correlaties tussen X variabelen berekenen
    * Correlaties tussen X en Y berekenen
    * Orthogonale variabelen RX voor X berekenen
    * Eigenvectoren R voor X berekenen
    * Diagonaal matrix D berekenen
    * Delta berekenen waarbij delta = wortel(D)
    * Lambda berekenen: lambda = R*delta*transpose(R)
    * Lambda^2 berekenen
    * Beta berekenen: beta = lambda * R
    * R^2 berekenen: R^2 = beta^2
    * Gewicht (bijdrage) berekenen: gewicht = lambda^2 * beta^2
    * Relatieve gewicht uitrekenen: gewicht / R^2 * 100

Voor stap drie wordt de functie `rwa()` gebruikt in R. Meer informatie over deze functie is hier te vinden: https://github.com/martinctc/rwa
Hier is ook terug te vinden dat vragenlijstdata valide is als input voor een RWA.

### Weergave
Berekende data voor de relatieve bijdragen en verschil score per dwarsdoorsnede (vorm, type HO en croho) worden geexporteerd naar .csv en in Power BI ingeladen en gevisualiseerd. 

## Technische details
Voor het jaar 2021 zijn alle bovenstaande stappen uitgevoerd in [R](https://www.r-project.org/), versie 4.0.5, binnen RStudio 1.4.1106. Berekeningen zijn gedraaid op de [online onderzoeksomgeving van de Hogeschool Utrecht](https://datascience.hu.nl/): de High Performance Cloud (HPC) omgeving gehost door SURFsara. 
Voor het jaar 2022 zijn alle stappen uitgevoerd in [R](https://www.r-project.org/), versie 4.1.3, binnen RStudio 2021.09.0 (Ghost Orchid). Berekeningen zijn gedraaid op de [online onderzoeksomgeving van de Hogeschool Utrecht](https://portal.live.surfresearchcloud.nl/): de Research Cloud (RC) omgeving van SURF. Hiervoor is gebruikgemaakt van van de Nederlandse nationale e-infrastructuur via een NWO beurs met referentie EINF-3303.