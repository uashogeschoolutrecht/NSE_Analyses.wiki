## Algemene methoden
### Beschrijving data
Als brondata gebruiken we het benchmarkbestand van de [Nationale Studenten Enquête voor Instellingen (NSE)](https://www.studiekeuze123.nl/nse-instellingen), zoals voorzien door studiekeuze123.nl. Voor deze jaarlijks terugkerende enquête zijn alle studenten die studeren aan een Nederlandse Hoger Onderwijs Instelling uitgenodigd en in het benchmarkbestand bevinden zich alle studenten die aan minstens 1 vraag hebben deelgenomen. De vragenlijst bestaat uit 57 vragen waarvan 56 met elk 5 Likertschaal antwoordmogelijkheden: 1-zeer ontevreden tot 5-zeer tevreden, waarbij antwoord 3 neutraal is. Eén enkele vraag ("Heb je dit collegejaar begeleiding gehad?") bestaat uit twee antwoordmogelijkheden: 1-Ja/2-Nee. 

### Algemene exclusiecriteria
De volgende exclusiecriteria zijn gehanteerd:
* Alle studenten die studeren bij een universiteit (`SoortHo` = 2): deze zijn out-of-scope voor onze NSE analyses.
* De vraag "Heb je dit collegejaar begeleiding gehad?", omdat de antwoordmogelijkheden afwijken van de standaard Likertschaal. 

### Data opschoning
Het brondata benchmarkbestand is opgeschoond door bovenstaande exclusiecriteria hierop los te laten. Daarnaast zijn ook alle verschillende typen missende velden (waarden -1 t/m -9) vervangen door 'NA'. Voor meer informatie over de verschillende typen missende velden, zie de door studiekeuze123 gepubliceerde Bestandsbeschrijving. 

## Data analyse
### Definitie subgroepen
Voor analyse van het NSE benchmarkbestand zijn de volgende kolommen gebruikt om data te selecteren:
* `Weegfactor`: Decimaal getal tussen 0 en 10 die de weging van een specifieke respondent (student) weergeeft.
* `BrinNaamActueel`: Naam van de instelling zoals nu op dit moment in gebruik is. 
* `CrohoActueel`: Naam van de opleiding zoals nu op dit moment in gebruik is. 
* `BaMa`: Het type hoger onderwijs (1 = Bachelor, 2 = Master, 3 = Associate Degree)
* `Opleidingsvorm3`: De vorm/variant van een opleiding (1 = voltijd, 2 = deeltijd, 3 = duaal) 
* Alle NSE vragenlijst kolommen (d.w.z. kolom 28 t/m kolom 84) met in elke kolom een getal 1, 2, 3, 4 of 5.

Verschillende niveaus van granulariteit: hoger onderwijstype, vorm en croho
Vergelijkingsgroep: Hogeschool Utrecht tegen benchmark

### Beschrijvende data analyse

Uitleg weegfactor > [Weegfactor & Normalisatie](https://github.com/uashogeschoolutrecht/NSE_Analyses/wiki/Methoden-weegfactor-&-normalisatie)
Berekenen gewogen gemiddelden
Berekenen N (let op: gewogen N is gelijk aan ongewogen N, want hier is voor genormaliseerd! Zie ook [Weegfactor & Normalisatie](https://github.com/uashogeschoolutrecht/NSE_Analyses/wiki/Methoden-weegfactor-&-normalisatie) voor een verdiepende uitleg hierover. 

### Significantie toetsing
De significantie test zoals wij die hebben gebruikt is in de basis het vergelijken van twee groepen met elkaar. De basis hypothese (H0) die gebruikt is, is: "Zijn de gemiddelden van de twee groepen gelijk aan elkaar"? Het vergelijken van groepen is altijd een groep met studenten die studeren aan de HU (de HU-groep) met een vergelijkingsgroep (benchmark). Er zijn twee verschillende benchmarks gebruikt, namelijk:
1. Randstand 6 grootste Hogescholen (R6). Dit zijn de volgende instellingen: Hogeschool van Amsterdam, De Haagse Hogeschool, Hogeschool INHOLLAND, Hogeschool Leiden en Hogeschool Rotterdam. 
2. Alle hoger onderwijs instellingen.
> Let op: beiden benchmark-groepen zijn zonder de Hogeschool Utrecht (hiermee wordt natuurlijk vergeleken!). 

Type t-Test: onafhankelijke Welch gewogen inclusief bootstrapping
Correctie voor multiple testing via FDR-variant Benjamini-Yekutieli (BY) 
Omgaan met performance problematiek

## Prioriteitenmatrix
Is nog in ontwikkeling; methoden zijn nog niet definitief.

## Technische details
Alle bovenstaande stappen zijn uitgevoerd in [R](https://www.r-project.org/), versie 4.0.5, binnen RStudio 1.4.1106. Berekeningen zijn gedraaid op de  [online onderzoeksomgeving van de Hogeschool Utrecht](https://datascience.hu.nl/): de High Performance Cloud (HPC) omgeving gehost door SURFsara. 