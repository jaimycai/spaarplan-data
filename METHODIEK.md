# Hoe wij prijzen meten

*Deze pagina is op 31 december 2026 gemaakt uit het scherm Hoe wij prijzen meten in de app Spaarplan, en zegt dus letterlijk hetzelfde. De getallen zijn geteld in de gegevens waar de app zelf mee draait.*

Deze app beweert niet dat iets goedkoop is — dat beweert elke folder. Hij legt de actieprijs naast wat het product eerder kostte en trekt daar één conclusie uit. Hieronder staat hoe die conclusie tot stand komt, welke regels erachter zitten, en wat wij niet kunnen zien.

## Waar de prijzen vandaan komen

Wij werken met twee lagen. De prijsgeschiedenis komt uit Checkjebon, een openbaar databestand onder de MIT-licentie dat sinds november 2022 dagelijks de prijslijsten van Nederlandse supermarkten vastlegt. Wij lezen die geschiedenis dag voor dag uit en bouwen er per product een eigen reeks van: welke prijs gold wanneer, en op hoeveel dagen hebben wij die prijs werkelijk gezien. In deze versie van de app loopt die reeks tot en met 12 december 2026.

Wat er op dit moment in de aanbieding is, komt uit PrijsProfeet. Die twee lagen doen verschillend werk: PrijsProfeet zegt wat nu een aanbieding heet, onze eigen reeks zegt of die aanbieding ook een verlaging is.

Onze reeks heeft gaten. Er zijn kalenderdagen waarop er niets binnenkwam, en die dagen tellen wij niet mee als meting. Waar het uitmaakt zetten wij erbij hoeveel meetdagen wij misten, want dertig kalenderdagen zijn nog geen dertig metingen. In de reeks die met deze versie meekomt, zagen wij op 472 dagen tussen 6 november 2022 en 12 december 2026 ergens een prijs veranderen.

## Bij de meeste winkels staat onze prijsbron stil

Checkjebon zet elke dag een nieuw bestand online, maar bij de meeste winkels veranderen de prijzen daarin al lange tijd niet meer. Op 27 september 2026 gold dat voor Albert Heijn, Jumbo, Lidl, PLUS, Dirk, DekaMarkt, Hoogvliet en Vomar. Bij PLUS zag onze bron sinds juli 2024 geen enkele prijs meer veranderen, bij Albert Heijn sinds november 2025.

Wat wij bij die winkels in de dertig dagen vóór een actie zien, is dus de prijs van toen. Dat zetten wij bij het product, met de datum erbij. Op het scherm Mijn winkels staat per winkel de laatste dag waarop onze bron daar een prijs zag veranderen.

Een negatief oordeel geven wij bij die winkels niet: een actie die wij met een prijs van een jaar geleden vergelijken, kan wel degelijk een verlaging zijn. Een positief oordeel laten wij staan, omdat een actieprijs die zelfs onder de oude prijs ligt, in de regel ook onder de prijs van nu ligt.

## Waar de winkels vandaan komen

De filialen op het scherm In de buurt komen uit OpenStreetMap (© OpenStreetMap- bijdragers, ODbL): plek, adres en, waar OpenStreetMap ze heeft, openingstijden. Dat is een aparte tabel naast onze prijsdata. Onze prijzen zijn webshopprijzen per keten. Wat een product in een bepaald filiaal kost weten wij niet, en dat zetten wij dus nergens neer. De afstand is hemelsbreed, vanaf de plek of postcode die je zelf koos.

## Waar de productfoto's vandaan komen

De foto's komen van de winkels zelf: bij een aanbieding uit PrijsProfeet, en anders van de webshop van de winkel. Waar de winkel ons geen foto geeft, komt hij uit Open Food Facts (© Open Food Facts-bijdragers, foto's onder CC BY-SA, de database onder de ODbL). Wij koppelen die alleen bij hetzelfde merk, dezelfde maat en vrijwel dezelfde naam. Zonder foto staat er de beginletter.

## Waar de zin 'Waarom deze week' vandaan komt

Bij elk gerecht staat per winkel een eigen zin die zegt waarom het deze week een goede keuze is, en je ziet de zin van de winkel die op datzelfde scherm staat. Die zin schrijft een taalmodel, op basis van precies de cijfers die wij bij díé winkel maten: de prijs per portie met en zonder actie, en welke ingrediënten daar in de aanbieding zijn. Daarna keurt code de zin: elk getal erin moet in die cijfers voorkomen, een andere keten mag niet genoemd worden en gezondheidsclaims en beschuldigingen zijn verboden. Een zin die daar niet doorheen komt, verdwijnt. Dan staat er liever niets. Het model kiest woorden, nooit getallen.

## Elke dag opnieuw gebouwd, met de datum erbij

De gegevens in deze app zijn geen momentopname die wij ooit een keer gemaakt hebben. Elke dag halen wij de nieuwe prijsdag op, bouwen wij de prijsreeksen opnieuw, vragen wij de lopende aanbiedingen op en berekenen wij elk oordeel opnieuw. Een vast tijdstip noemen wij niet: de ronde wacht op de bronnen, en hoe laat hij klaar is wisselt per dag. De stand die je nu voor je hebt komt uit de ronde van 31 december 2026.

Die ronde publiceert alles of niets. Er wordt gebouwd in een aparte map, en pas als alle controles gehaald zijn wordt die map in één keer omgewisseld: de databestanden zijn nooit half nieuw. Zakt het aantal aanbiedingen te hard, mist een gerecht zijn prijs of ziet een databestand er beschadigd uit, dan gaat de ronde niet door en blijft de vorige stand staan.

Dat is een bewuste keuze, en het is de reden dat er soms een dag tussen zit: een oudere waarheid is beter dan een verse onwaarheid. De datum waarop wij voor het laatst gebouwd hebben staat onderaan deze pagina, zodat je het zelf kunt zien. Zijn de gegevens op je telefoon ouder dan anderhalve dag en ligt er nog geen nieuwere stand klaar, dan staat dat ook bovenaan Vandaag.

## De stand van vandaag

Zo ziet dit bestand er nu uit: 11.150 aanbiedingen die vandaag nog lopen, naast een prijsgeschiedenis die tot en met 12 december 2026 loopt. Aanbiedingen waarvan de einddatum voorbij is tellen wij hier niet mee, net zomin als op Vandaag. Elke aanbieding krijgt precies één oordeel.

De eerste drie zijn een oordeel over de verlaging. Bij vers zetten wij onze meting er wel naast maar spreken wij dat oordeel niet uit, en bij de laatste zeggen wij helemaal niets. Hoe groot dat laatste deel is, staat hieronder.

| Oordeel | Aantal | Aandeel |
|---|---:|---:|
| Echt voordeel | 3.077 | 28% |
| Eerder al zo goedkoop | 23 | 0,2% |
| Geen verlaging in de webshopprijs | 65 | 0,6% |
| Vers: wij geven geen oordeel over de korting | 734 | 7% |
| Te weinig gegevens | 7.251 | 65% |

## Wat "te weinig gegevens" betekent

Een aanbieding krijgt dat label als wij er geen eigen prijsreeks bij hebben waaruit wij een referentieprijs kunnen halen. Dat gebeurt op twee manieren. Óf wij vinden het product niet terug in onze prijsgeschiedenis — de aanbiedingenbron en de prijsgeschiedenis schrijven productnamen niet hetzelfde op, en wij koppelen alleen wat wij zeker weten. Óf wij vinden het wel terug, maar volgden het te kort of te onregelmatig om over dertig dagen iets te kunnen zeggen.

Dat is geen randgeval. Het overkomt vandaag 7.251 van de 11.150 aanbiedingen: 65%. Bij geen enkele daarvan staat een referentieprijs in onze gegevens, dus er valt ook niets te tonen — geen bedrag, geen percentage, geen grafiek met een stippellijn.

Wij tonen die aanbiedingen wél. Ze staan in Zoeken en je kunt ze op je lijst zetten, met het bedrag dat de winkel noemt erbij. Wat er niet bij staat is een oordeel van ons, want dat hebben wij niet. Zo een aanbieding kan uitstekend zijn. Wij weten het alleen niet, en dat is iets anders dan dat hij niets voorstelt.

Bij hele winkels kan dat zo zijn. Van ALDI, Coop, Ekoplaza, SPAR en Vomar draagt vandaag geen enkele aanbieding een oordeel: bij geen van die producten hebben wij een prijs waar wij de actie tegen kunnen toetsen. Dat staat ook bij Mijn winkels, met de aantallen erbij. Kun je zo een winkel daar aanvinken, dan zie je het dus voordat je dat doet. Winkels waarvan onze prijsbron helemaal stilviel staan er apart en zijn niet te kiezen.

## Wij meten webshopprijzen, geen schapprijzen

Alles wat wij tonen komt uit de online winkels van de ketens. Een supermarkt mag in het filiaal een andere prijs voeren dan op de website, en veel acties gelden alleen in de winkel of alleen in een regio. Die zien wij niet.

Wijkt de prijs in het schap af van wat hier staat, dan heeft het schap gelijk. Wij zijn een tweede meting, geen kassa.

## De vijf oordelen

Elk product dat wij tonen krijgt precies één van deze vijf. Ze staan er niet om een winkel te beoordelen maar om te zeggen wat de prijzen van eerder laten zien.

**Echt voordeel** — De prijs van vandaag ligt onder de laagste prijs die wij in de dertig dagen daarvoor bij die keten maten. Het bedrag en het percentage rekenen wij op die laagste eerdere prijs, en wij zetten erbij hoe vaak wij in die periode gemeten hebben. Staat onze prijsbron bij een keten stil, dan vergelijken wij met de gewone prijs die de winkel zelf opgeeft, en kijken wij in ons archief van folders of het product in de dertig dagen ervoor al zo goedkoop in de folder stond. Bij elk product staat waarmee wij vergeleken.

**Eerder al zo goedkoop** — De prijs van vandaag ligt wel onder de laagste prijs die wij in de dertig dagen daarvoor bij die keten maten, maar minder dan tien cent of minder dan vijf procent eronder. Zo een verschil noemen wij geen verlaging, en wij rekenen er dus ook geen bedrag of percentage op.

**Geen verlaging in de webshopprijs** — Wij zagen de webshopprijs niet dalen. Dit is een meting en geen oordeel over de aanbieding: de winkel kan er een voordeel in zien dat in de webshopprijs geen spoor nalaat. Is er een voorwaarde zoals 1 + 1 gratis, dan zetten wij die erbij en rekent ons percentage op de stuksprijs die daarbij hoort.

**Vers: wij geven geen oordeel over de korting** — Bij verse producten schrijft de wet geen referentie van dertig dagen voor, en wij doen over de verlaging dan ook geen uitspraak. Wij zetten er alleen onze eigen meting naast: de laagste prijs die wij in diezelfde dertig dagen bij die keten maten, met het aantal dagen waarop wij toen gemeten hebben.

**Te weinig gegevens** — Wij hebben dit product te kort of te onregelmatig gemeten om er iets over te zeggen. Dan zeggen wij niets. Dat overkomt een groot deel van de catalogus, en dat is de bedoeling.

## De dertig dagen komen uit de wet

Wie een prijsverlaging aankondigt, moet daarbij de laagste prijs vermelden die hij in de dertig dagen vóór die verlaging hanteerde. Dat staat in artikel 5a van het Besluit prijsaanduiding producten, de Nederlandse uitwerking van de Europese Omnibusrichtlijn. De regel bestaat omdat een prijs die eerst kort omhoog gaat en daarna met veel vertoon weer zakt, anders als korting zou tellen.

Wij hanteren hetzelfde venster van dertig dagen, met onze eigen prijsgeschiedenis als bron. Waar die stilstaat, toetsen wij aan de gewone prijs die de winkel opgeeft en aan de folders van die dertig dagen. Wij toetsen daarmee niet of een winkel zich aan die regel houdt — wij weten niet welke prijs hij in zijn eigen administratie als referentie voert. Wij zeggen alleen wat wij in die dertig dagen zelf gezien hebben.

## Wat er de weken ervoor in de folder stond

Sinds 11 september 2026 bewaren wij elke actie die wij in de folders van de winkels zien: het product, de prijs, de voorwaarde, en van wanneer tot wanneer. Bij elk product zie je welke acties er eerder waren.

Stond dezelfde prijs, of een lagere, met dezelfde voorwaarde in de dertig dagen vóór een actie al in de folder, dan noemen wij die actie geen echt voordeel. Tegenover die weken is het geen verlaging, en dat is dezelfde vraag als die van de wet hierboven.

Wanneer een product weer in de aanbieding komt, voorspellen wij niet. Op 1 oktober 2026 hebben wij dat opnieuw nagemeten op 32 peildata en 5.607 producten: een voorspelde week zat 25 van de 100 keer goed, en een gok zat 27 van de 100 keer goed. Wat een winkel al bekendmaakte, de folder van volgende week, zetten wij wel bij het product.

## Waarom verse producten daarbuiten vallen

Datzelfde artikel maakt een uitzondering voor producten die snel bederven of maar kort houdbaar zijn: groente, fruit, vlees, vis, zuivel en brood. Een referentie van dertig dagen slaat daar nergens op, want de partij van vandaag is niet de partij van vorige maand en de prijs beweegt met het seizoen en de oogst mee.

Bij zulke producten laten wij het oordeel over de verlaging weg en zetten wij onze eigen meting uit diezelfde dertig dagen ernaast. Welke producten dat zijn leiden wij af uit de categorie die de bron meegeeft en uit woorden in de productnaam. Er is geen twijfelpad: één treffer is genoeg. Dat gaat dus ook mis. Een douchegel of een allesreiniger met het woord yoghurt of bloemen in de naam krijgt zo het label vers, terwijl daar niets aan bederft.

## Het percentage rekenen wij op de referentieprijs

Een korting kun je op twee manieren uitrekenen: op de prijs van gisteren of op de laagste prijs uit de dertig dagen ervoor. Het Hof van Justitie van de Europese Unie besliste in de zaak C-330/23 (Aldi Süd) dat het die laatste moet zijn. Anders zou een winkel de prijs eerst kunnen verhogen en daarna een korting kunnen berekenen op een bedrag dat bijna niemand betaald heeft.

Wij doen het net zo. Kost een product vandaag € 1,50 en was het gisteren € 2,00, maar maten wij binnen die dertig dagen ook € 1,60, dan is € 1,60 onze referentie en rekenen wij het percentage daarop. Dat levert een lager, maar eerlijker getal op.

## Wat wij niet zien

Wat een bulkactie kost als je er maar één meeneemt. Onze bron geeft de stuksprijs zoals hij ónder de actie geldt: bij 1 + 1 gratis is dat de prijs per stuk als je er twee pakt. Wij rekenen ons percentage op dat bedrag en zetten de voorwaarde erbij, op de kaart, op je lijst en bij het product. Wat één stuk los kost staat er niet in, dus dat zeggen wij ook niet.

Ledenprijzen. Een korting die alleen geldt met Bonuskaart, Lidl Plus of Jumbo Extra's tonen wij alleen als onze bron hem noemt, en dan met de pas erbij ("€ 0,49 met Lidl Plus"). Noemt de bron hem niet, dan zien wij hem niet, en vullen wij hem ook niet aan.

De prijs in de winkel zelf. Zie hierboven: wij meten webshops. Wat er op het schapkaartje staat, in welk filiaal dan ook, is voor ons onzichtbaar.

De voorwaarde bij sommige acties. Wij lezen hem uit de tekst van de winkel en uit de velden van onze bron: 1 + 1 gratis, 2 + 1 gratis, 2e halve prijs, 3 voor € 5,00. Die zetten wij erbij. Noemt onze bron een prijs bij meer stuks zonder te zeggen hoeveel, dan tonen wij hem als gewone actieprijs: bij de producten die wij op de site van de winkel nakeken, was dat een prijs per stuk. Volumevoordeel van Albert Heijn is een pak met korting, en de prijs is die van dat pak. En een actievorm die onze bron niet kent, komt bij ons zonder voorwaarde binnen. Dan staat er bij die prijs niets, terwijl er in de winkel wel een voorwaarde aan kan hangen.

## Wat wij met opzet weglaten

Alcohol, tabak en zuigelingenvoeding komen niet op Vandaag en niet bij Koken, ook niet als wij er een verlaging van maten; dat zijn er vandaag 1.388 van de 11.150. Voor zuigelingenvoeding is dat de wet: het Warenwetbesluit Zuigelingenvoeding verbiedt prijsacties. Voor alcohol en tabak is het onze eigen keuze — een app die kortingen aanprijst hoort dat met deze producten niet te doen. Zoeken vindt ze wel, want iets onvindbaar maken is geen eerlijkheid.

## Wij zeggen liever niets dan iets onjuists.

Daarom staat er bij een groot deel van de producten dat wij te weinig gemeten hebben, is de feed soms dun, en vullen wij een gat in onze reeks nooit op met een schatting.

---

Prijsgeschiedenis: Checkjebon (MIT, open data), door ons gemeten tot en met 12 december 2026. Aanbiedingen: PrijsProfeet. Deze gegevens zijn gebouwd op 31 december 2026. Wij bouwen ze elke dag opnieuw, en deze datum zegt welke stand je ziet.
