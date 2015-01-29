tutor-tool
==========
##Proposal Programmeerproject##

####Algemene informatie####
- Naam: Michiel Pauw
- Studentnummer: 5789397
- Vak: Programmeerproject (Minor Programmeren)
- Naam applicatie: Rekenbijles
- Platform: Android
- IDE: Eclipse with Android Development Tools plugin
- Doel: helpen inzichtelijk te maken wat een leerling fout doet bij rekenopdrachten.
- Gemaakt voor: basisschoolleerlingen

####Opmerking####
Aangezien deze applicatie primair gericht is op Nederlandse basisschoolleerlingen heb ik besloten de ReadMe en dit design in het Nederlands te schrijven. De code zal in het Engels geschreven worden, maar de taal in de applicatie zal Nederlands zijn (al zal er niet heel veel tekst in voorkomen).

####Samenvatting####
Het doel van deze applicatie is diagnosticeren van denkfouten bij leerlingen die problemen hebben met rekenen. De applicatie zal rekenproblemen genereren die een leerling moet beantwoorden. Deze antwoorden zullen geanalyseerd worden om te achterhalen in welke stappen van het rekenproces mogelijkerwijs fouten worden gemaakt. De hypothese die hieruit voort komt zal getest worden met nieuwe, specifieke vragen.

####Omschrijving van het probleem####
Rekenen en wiskunde zijn vakken waar menig leerling problemen mee heeft. Bij algebra en calculus zijn veel problemen te wijten aan de abstractie van de stof. Echter, bij rekenen gaat het vaak fout bij het volgen van stappen die een leerling moet zetten om een probleem op te lossen. Volgens een methode die geleerd wordt op de basisschool (rechts naar links) moet de leerling de volgende stappen volgen:
- Neem de twee getallen.
- Zet de getallen boven elkaar, naar rechts uitgelijnd.
- Tel de getallen in de meest rechter kolom (indien relevant) bij elkaar op (voor nu ga ik er vanuit dat optellen van eenheden goed gaat, ook niet per se vanzelfsprekend).
- Is het resultaat bij de vorige stap groter of gelijk aan tien, schrijf dan alleen de eenheid (het meest rechter getal) op. Schrijf het tiental boven de kolom links van de eenheden.
- Tel de tientallen bij elkaar op en beschouw ze hierbij als eenheden. Tel hierbij ook het getal op dat in de vorige stap boven deze kolom is geschreven.
- Mocht dit resultaat groter dan tien zijn, schrijf dan alleen de eenheid op, schrijf het tiental boven de kolom hier links van.
- Ga zo door tot alle kolommen behandeld zijn.

Deze (waarschijnlijk onvolledige) methode van optellen geeft al een idee dat er veel momenten zijn waarop een leerling een fout kan maken. Het volgende voorbeeld komt uit een artikel van Brown (Diagnostic Models for Procedural Bugs in Basic Mathematical Skills, Cognitive Science, Volume 2, Issue 2, pages 155–192, April 1978). Mocht een leerling bij 17 + 5 als antwoord 13 invullen, dan is er ergens waarschijnlijk iets fout gegaan. Nu kun je hopen dat de leerling na verloop van tijd (na vele malen gehoord te hebben dat zijn antwoord fout is) zelf erachter komt waar zijn denkfout zit. Dit is echter niet aan te nemen. Als de leerling vervolgens bij 18 + 6 het antwoord 15 invult en ook 43 + 79 = 23 geeft, dan kan een vermoeden ontstaan over de denkfout: de leerling telt het getal dat gedragen wordt op bij de kolom waarin hij net gewerkt heeft. Nu zou de leraar de conclusie trekken dat hij de denkfout heeft gevonden. Echter, er zijn heel veel mogelijke denkfouten te maken bij optellen. Dit blijkt als de leerling bij 21 + 39 het antwoord 15 geeft. De vorige theorie was kennelijk onjuist (of de leerling maakt meerdere fouten). Wat nu mogelijk lijkt: de leerling telde alle losse getallen op, zonder daarbij de kolommen in acht te nemen. Om dit te bevestigen zullen er nog meer specifieke problemen voorgeschoteld moeten worden en zo krijgt de leraar een steeds beter idee van de achterliggende denkfout. Deze manier van testen of een leerling een bepaalde denkfout maakt is nuttig, omdat je de leerling veel specifieker kan begeleiden met het verhelpen van een rekenprobleem.

Er zijn echter grote problemen met de implementatie van deze methode. Het aantal mogelijke fouten dat gemaakt kan worden bij het gehele proces van optellen is enorm. Daarom is het bijhouden van een lijst met bugs (en de antwoorden die door deze bugs gegenereerd zouden worden) niet efficiënt. Dit kan misschien werken voor alleen optellen, maar zodra iemand in een som moet optellen en vermenigvuldigen, wordt het praktisch onmogelijk om alle foute antwoorden bij te houden. Daarom is er een systeem nodig dat veel meer focust op de mogelijke fouten die gemaakt worden in de losse stappen van het algoritme dat gevolgd wordt bij optellen.

####Doel van het project####
Het doel van het project is om een prototype Android applicatie te maken die een diagnose kan doen van waar een basisschoolleerling fouten maakt bij het rekenen. Aanvankelijk zal de applicatie in staat zijn om rekenproblemen op basisschoolniveau te genereren in verschillende categorieën (aftrekken om mee te beginnen, optellen, delen, vermenigvuldigen, combinaties van deze manipulaties in een later stadium). De gebruiker krijgt dan de mogelijkheid om een antwoord te geven op deze vragen.

Als het voorgaande goed functioneert zal de applicatie uitgebreid worden met een dieper analysesysteem. Aan de hand van een aantal (tien) vragen zal de applicatie een idee krijgen waar de leerling moeite mee heeft. Het zal dit doen aan de hand van "Cognitive Diagnosis with a norm model", zoals beschreven in Model-based cognitive diagnosis van John Self (User Modeling and User-Adapted Interaction 3: 89-106, 1993). Hieronder staat een diagram van Technical Diagnosis: een systeem om erachter te komen waarom, bijvoorbeeld, een elektrisch circuit niet goed functioneert. Het idee hierachter is dat je alleen de onderdelen vervangt die niet goed lijken te werken, om vervolgens opnieuw te testen of het systeem goed werkt. Self bedacht dat dit diagram mogelijkerwijs ook op leerlingen toegepast zou kunnen worden. In het diagram dient dan het 'device' vervangen te worden door de 'leerling'. De 'input' en 'output' worden respectievelijk 'vragen' en 'antwoorden'. De 'blueprint' wordt een 'norm model'. En tot slot zal er bij een leerling geen eenduidige betekenis kunnen worden gegeven aan 'repair'. Hier kom ik ook later op terug.

![](https://github.com/michielpauw/tutor-tool/blob/master/doc/Cognitive%20Diagnosis.jpg)

Het norm model is feitelijk het algoritme dat de leerling geacht wordt te doorlopen om tot een goed antwoord te komen. Dit algoritme is in het geval van rekenen meestal niet eenduidig, maar dat is geen (groot) probleem. Als we dit norm model implementeren als de juiste methode (het Component Connection Model (CCM)), hoeven we niet meer alle mogelijke denkfouten die kunnen optreden bij optellen of aftrekken in een keer te beschouwen. Nu is het mogelijk om te vragen: de leerling heeft op die vraag X als (fout) antwoord te geven. Is dat mogelijkerwijs te verklaren door een fout in die denkstap? Als dat het geval is, dan zal die stap opgenomen worden in een verzameling van mogelijke denkfouten (bugs). Nadat alle vragen beantwoord zijn, zal de applicatie inventariseren welke denkstap het vaakst mogelijkerwijs fout is gegaan. Er zullen vervolgens nieuwe vragen gegenereerd worden waarbij de kans op problemen die veel voorkomende bugs testen groter is, dan problemen die minder vaak voorkomende bugs testen.

Een belangrijk punt om hierbij in gedachte te houden, is het feit dat er bij leerlingen nooit sprake zal zijn van absolute zekerheid dat een bepaalde denkfout verantwoordelijk is voor een fout antwoord. Een leerling kan immers 'per ongeluk' iets fout, of juist goed doen. Daarom zal alleen "naar waarschijnlijkheid" een denkfout aan te wijzen zijn.

Als uiteindelijk een denkfout met grote waarschijnlijkheid verantwoordelijk blijkt voor foute antwoorden komt de repair stap. Dit zal niet de prioriteit worden tijdens dit project, aangezien de focus op de diagnose ligt. Niettemin zal de applicatie aangeven bij welke stap er waarschijnlijk iets fout gaat. Het overbrengen van deze kennis en het corrigeren van deze fout is iets waarbij je tegen didactische uitdagingen aan loopt.

De focus van het project zal liggen op de functionaliteit van de geïmplementeerde algoritmes. Tevens zal ik een gebruiksvriendelijke interface genereren.

##Voortgang##
####Week 1####
In week 1 ben ik voornamelijk bezig geweest met het creëren van een User Interface die getoond wordt tijdens het oplossen van problemen. Hierbij heb ik gekozen om een standaard Android input line achterwege te laten. Niet alleen ziet dit er niet mooi uit, maar mocht een leerling van rechts naar links rekenen, dan is tekst die van links naar rechts tevoorschijn komt onhandig. Daarom heb ik besloten dat de gebruiker op cirkelvormige knopjes kan drukken met getalletjes erop. Als een knopje ingedrukt is, dan kan de gebruiker op de rondjes klikken die bedoeld zijn voor de antwoorden. Hier komt dan het bijbehorende getal te staan.
Voor het design van mijn applicatie heb ik gekozen om kleuren te gebruiken zoals gedefinieerd door Google's Material Design. De voornaamste kleuren in mijn applicatie zijn verschillende kleuren blauw en een lichte oranje kleur is de accentkleur.
Ook heb ik een heel simpele generator van problemen geïmplementeerd. Vooralsnog genereert deze generator alleen puur willekeurige getallen.

####Week 2####
In week 2 ben ik voornamelijk bezig geweest met het implementeren van een geschikt algoritme om alle mogelijke bugs aan bod te laten komen. Het resultaat is dat ik nu itereer over alle mogelijke combinaties van gates en vervolgens maak ik deze 'buggy'. Als een gate voor komt in een configuratie die een fout antwoord kan verklaren, dan zal ik deze gaat voor de rest van dit probleem niet meer beschouwen. Uiteindelijk heeft Harrie mij geholpen om mijn algoritme te optimaliseren. 
Het implementeren van de stappen voor aftrekken uit het artikel van John Self ging vrij gemakkelijk. Alleen het bepalen welke waarde een gate moet geven als deze buggy is, is lang een probleem gebleven en kan waarschijnlijk zelfs aan het einde van het project nog geoptimaliseerd worden. Een groot verschil met wat ik heb geïmplementeerd en het artikel van Self, is dat in mijn algoritme de gates die meer dan één output hebben, beschouwd worden als twee aparte gates.

####Week 3####
In week 3 heb ik de analyse van meerdere problemen geïmplementeerd. Aan de hand van deze implementatie kan ik nu zien welke bugs vaak voorkomen. Aan de hand hiervan creëer ik een scherm waar eenvoudig wordt aangegeven welke bugs je nu precies gemaakt hebt: er verschijnt een histogram waarop duidelijk wordt in welke verhouding de bugs voorkomen met eronder een lijst die de bugs beschrijft.

####Week 4####
In week 4 heb ik een uitgebreidere GenerateProblems Class geïmplementeerd. In plaats van willekeurige opdrachten, genereert deze Class nu ook problemen die specifiek gericht zijn om te testen of een gebruiker een bepaalde denkfout maakt. Hij kijkt naar hoe vaak een bug is voorgekomen in de vorige analyseronde(s). Naarmate deze in verhouding vaker voor komt, zal de kans groter zijn dat er een vraag gegenereerd wordt die deze bug test.
Aanvankelijk was ik van plan om de analyse te verbeteren door voor elk probleem dat gegenereerd wordt, te bekijken welk bugs mogelijkerwijs voor een fout antwoord kunnen zorgen. Zodoende weet je niet alleen welke bugs vaak voor komen, maar vooral ook de verhouding tussen hoe vaak een bug gemaakt wordt en hoe vaak een bug überhaupt gemaakt kan worden. Uiteindelijk heb ik besloten dit niet te implementeren, aangezien het er niet naar uit zag dat het betrouwbaar zou werken aan het einde van de week.
Ik ben bezig geweest om al mijn code op te schonen. Tevens heb ik alle views in aparte layouts geplaatst, zodat de applicatie op alle telefoons er goed uit zal zien. Tot slot heb ik een extra informatie tabje gecreëerd, waar men terecht komt als men het histogram weg schuift. Hier staan problemen waarin een specifieke bug voor kwam. De lijst met tekst waarin wordt verteld wat iemand fout doet, kan ook verschoven worden naar een aantal punten waar staat wat een mogelijke oplossing is voor het probleem.

##Framing the problem##

####Minimum Viable Product####
- Een applicatie die in staat is om specifieke rekenproblemen te genereren met verschillende moeilijkheidsgraden, waarop de gebruiker antwoord kan geven. Het programma controleert of het antwoord juist is.
- Het implementeren van een gedetailleerd Norm Model van optellen en aftrekken.
- Een algoritme dat in staat is om aan de hand van foute antwoorden te analyseren waar mogelijkerwijs (basis) denkfouten worden gemaakt door de gebruiker. Aan de hand hiervan zullen mogelijke diagnosen opgesteld worden in de vorm van verzamelingen van onderdelen die mogelijkerwijs niet goed werken. Dit algoritme zal nog niet elke denkfout herkennen.
- Een Activity waarin getoond wordt wat de leerling met welke waarschijnlijkheid fout doet. Hier kan ook gezien worden uit welke antwoorden op welke vragen deze analyse voortkomt.
- Het genereren van specifieke rekenproblemen die de hypothese kunnen bevestigen of verwerpen.

####Nice To Have (and implemented)####
- Een histogram zodat de verhouding tussen de mogelijke bugs meteen visueel zichtbaar is.
- Een extra view die aangeeft bij welke problemen een specifieke bug op is getreden.
- Een korte omschrijving van een bug die ontstaan is en een korte mededeling hoe deze bugs eventueel verholpen kan worden.

####Design beslissingen####
Het grootste deel van de app speelt zich af in de ProblemActivity. Hiervandaan wordt alles aangestuurd wat relevant is. Feitelijk worden alle zelf geïmplementeerde Classes direct of indirect vanuit deze Activity aangeroepen. Ik heb besloten om geen aparte Activity te creëren voor het tonen van de bugs. Zodoende wordt minder de indruk gewekt dat na één ronde van vragen de gebruiker 'klaar' is met de app.

Over het geheel is de modularisatie van de Classes logisch. Echter, omdat deze app nog geen implementatie van optellen, delen en vermenigvuldigen heeft, lijkt de hiërarchie in de BuggyHandler en SubtractionAlgorithm niet geheel logisch. Het idee is echter dat een, later te implementeren, AdditionAlgorithm vlekkeloos ook een child van BuggyHandler kan zijn. Een vergelijkbaar punt doet zich voor bij de ProblemAnalysis en AnswerAnalysis als children van Analysis. Op dit moment wordt de ProblemAnalysis nog niet ten volle gebruikt en daarom is de hiërarchie hier ook nog niet heel relevant.

####Classes####

![](https://github.com/michielpauw/tutor-tool/blob/master/doc/class_overview.jpg)

######Activities######
- MainActivity - hier kan de gebruiker kiezen welke vorm van rekenen behandeld wordt.
- ProblemActivity - hier zal de gebruiker (tien) rekenproblemen oplossen. Tevens zal hier de analyse van de gegeven antwoorden getoond worden.

######Eigen Classes######
Voor een gedetailleerder overzicht van de methods per Class, heb ik een aparte Wiki ingericht. Hier enkel een korte omschrijving van elke Class die ik geïmplementeerd heb.
- Class GenerateProblems om rekenproblemen te genereren. Deze Class zal ook in staat zijn om met input vanuit Diagnose specifieke rekenproblemen te creëren.
- Class Analysis waar elke analyse van antwoorden uit gereguleerd wordt en waar alle bugs die gevonden zijn tijdens de analyse gesorteerd worden.
    - Child Class ProblemAnalysis: verantwoordelijk voor het analyseren van de problemen. De volledige functionaliteit hiervoor is nog niet geïmplementeerd, maar het zal in de toekomst de analyse nauwkeuriger maken.
    - Child Class AnswerAnalysis: hiervandaan worden de antwoorden geanalyseerd en worden String arrays gegenereerd die de voorgekomen bugs omschrijven.
- Class BugHandler: deze Class is verantwoordelijk voor het creëren van een lijst waarmee zijn child classes weten welke poorten buggy zijn op een bepaald moment. Tevens voegt het bugs die een verklaring zijn voor een bepaald fout antwoord toe aan een lijst met mogelijke bugs.
    - Child Class SubtractionAnalysis: deze Class doorloopt het algoritme voor aftrekken en bekijkt wat de uitkomsten zijn als bepaalde poorten buggy zijn.
- Class IterationGates: deze Class levert de gates die in de volgende iteratie als buggy aangemerkt moeten worden. Deze Class wordt aangeroepen door BugHandler.
- Class UICreator: creëert User Interface elementen die op meerdere momenten in de app getoond worden.
    - Child Class MoreInfoUICreator: creëert User Interface elementen die worden getoond als alle problemen zijn opgelost.
    - Child Class ProblemUICreator: creëert User Interface elementen die specifiek getoond worden op het moment dat er problemen opgelost moeten worden.
- Class Utilities: een Class waarin handige tools staan die static aangeroepen kunnen worden door ander Classes. Deze Class bevat een numberBreaker die een getal opbreekt in een array van zijn losse nummers.
- Class DrawView: een Class die de method onDraw van View override. Hierdoor kunnen plaatjes gegenereerd worden. In het geval van deze applicatie histogram balkjes en cirkels voor achter antwoorden.

######Built-in Classes######
Dit zijn de classes die ik gebruik in de applicatie.
- Activity
- Context
- Color
- Typeface
- RootElement
- DisplayMetrics
- Gravity
- ArrayAdapter
- Button
- ImageView
- RelativeLayout
- TextView
- ActionBarActivity
- Intent
- Bundle
- Menu
- MenuItem
- View
- Random
- ListActivity
- AdapterView
- ListView
- Paint
- Canvas

####Mockup sketch####
![](https://github.com/michielpauw/tutor-tool/blob/master/doc/mockup.png)