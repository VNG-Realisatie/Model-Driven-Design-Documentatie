# Bepaling Stereotypes en TV's

M.b.v. dit proces kan t.b.v. het in paragraaf 3 van de Profielmigratie genoemde vooronderzoek d.m.v. enkele geautomatiseerde handelingen bepaald worden:
* welke stereotypes en tagged values uit de EA Toolbox gebruikt worden, 
* welke NIET gebruikt worden 
* en welke extra zijn toegevoegd. 

Aan de hand daarvan kan het mapping bestand opgesteld worden.

## Werkwijze

Download het bestand 'determineStereotypesAndTVs.zip' en pak dat uit

1. Download het bestand '[determineStereotypesAndTVs.zip](../blob/Profiel-migratie/docs/bestanden/determineStereotypesAndTVs.zip)' en pak dat uit in de folder 'C:\Temp'. Als het goed is staat daarin dan de folder 'determineStereotypesAndTVs'.
   Een andere locatie mag ook maar dan moeten wel de variabelen 'CSV_TOOLBOX' en 'CSV_XMI' in de Excel macro 'MIM_XMI_Vergelijking' aangepast worden (zie Excel bestand van stap 5);
2. Plaats het profiel bestand (het toolbox xml bestand) in de folder 'C:\Temp\determineStereotypesAndTVs\CreateCSVs\inputXslt'.
   Standaard staat daarin al 'VNGR-MIM-1.2-Grouping-NL.ea-toolbox.xml'. Je mag een andere toolbox gebruiken maar dan moet je wel regel 11 in
   het bestand 'CreateCSVs-saxon9he.bat' aanpassen;
3. Creëer een XMI bestand van het te migreren model, noem dit Model.xmi en plaats het eveneens in de folder
   'C:\Temp\determineStereotypesAndTVs\CreateCSVs\inputXslt';
4. Start de batch file 'C:\Temp\determineStereotypesAndTVs\CreateCSVs\CreateCSVs-saxon9he.bat';
5. Open het bestand 'C:\Temp\determineStereotypesAndTVs\AnalyseStereotypesAndTVs\excel\Vergelijk stereotypes en tagged values.xlsm';
6. Start d.m.v. 'Alt-F8' de macro 'VergelijkMimToolboxMetXmiAuto'.

Je ziet een lijst met 4 kolommen waarbij in eerste 2 kolommen de stereotypes en de daarbij horende tagged values staan.
M.b.v. de derde kolom kun je zien welke stereotypes en tagged values er in het te migrereren xmi bestand worden gebruikt (door alle regels met de waarde 'Wordt niet gebruikt' eruit te filteren). 
Daarna zie je direct waar het xmi bestand nog extra stereotypes en tagged values gebruikt. Dat zijn de stereotypes en/of tagged values die je moet mappen.
