In het script NSE_prioriteitenmatrix-berekeningen.Rmd wordt voor een heel aantal dwarsdoorsneden een relative weight analysis (rwa) uitgevoerd. Soms kan het voorkomen dat de relatieve bijdragen die worden berekend in dit model voor elk van de voorspellende variabelen (NSE vragen) een negatieve waarde heeft. Hier een korte uitleg waarom dit voorkomt en hoe deze te interpreteren.

## Waarom zie ik negatieve relatieve bijdrages?
Functioneel is de verwachting wel de verschillende vragen positief correleren met de algemene vraag "Hoe tevreden ben jij met je opleiding in het algemeen?". Bijvoorbeeld: als een student positief is over docenten, dan zal de student ook positief zijn over de opleiding in het algemeen; dit is een positieve correlatie. In uitzonderlijke gevallen (vaak bij een kleine N) kan het zo zijn dat er een geen tot een zwakke correlatie bestaat tussen een vraag en de algemene vraag, bijvoorbeeld: als een student positief/negatief is over docenten betekent zie je dat niet terug in zijn of haar score voor de opleiding in het algemeen. Dit kan er tot leiden dat in het verklarende model er voor zo'n vraag een negatieve relatieve bijdrage uit het rwa model komt: dit houdt in dat deze vraag een negatieve bijdrage heeft op de R^2 (zie ook https://martinctc.github.io/rwa/). In de praktijk zal dit niet veel voorkomen (alleen bij dwarsdoorsneden met kleine N), en dan ook met zeer kleine negatieve relatieve waarden. 

## Hoe interpreteer ik een negatieve relatieve bijdrage?
De vraag in kwestie draagt negatief bij aan de algemene vraag "Hoe tevreden ben jij met je opleiding in het algemeen?". Dat betekent dat een _lagere_ score op deze vraag leidt tot een _hogere_ de algemene tevredenheid. 

## Wil je geen negatieve waardes?
Dan adviseren wij één of meerdere van de volgende vervolgstappen uit te voeren in je script/visualisatie:
- Niet tonen in visualisaties van negatieve relatieve bijdrages
- De drempelwaarde voor het uitvoeren/tonen van de rwa verhogen (nu: N >= 10).
- Uitkomsten van rwa modellen met een lage voorspellende waarde (d.w.z. lage R^2) excluderen
- Alleen een rwa uitvoeren op een model waarbij de vragen matig tot goed (r >= 0.4) correleren met de algemene vraag, en/of de vragen met een lage correlatiecoëfficiënt excluderen uit het model. Dit is overigens niet helemaal onomstreden omdat zo'n vraag vaak wél correleert met andere vragen in het model (multicollineariteit). Je zult dus vervolgtesten moeten doen op de R^2 voor en na het verwijderen van zo'n voorspellende variabele. 