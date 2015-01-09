Rekenbijles
============

##Framing the problem##

####Minimum Viable Product####
- Een applicatie die in staat is om specifieke rekenproblemen te genereren met verschillende moeilijkheidsgraden, waarop de gebruiker antwoord kan geven. Het programma controleert of het antwoord juist is.
- Het implementeren van een gedetailleerd Norm Model van optellen en aftrekken.
- Een algoritme dat in staat is om aan de hand van foute antwoorden te analyseren waar mogelijkerwijs (basis) denkfouten worden gemaakt door de gebruiker. Aan de hand hiervan zullen mogelijke diagnosen opgesteld worden in de vorm van verzamelingen van onderdelen die mogelijkerwijs niet goed werken. Dit algoritme zal nog niet elke denkfout herkennen.
- Een Activity waarin getoond wordt wat de leerling met welke waarschijnlijkheid fout doet. Hier kan ook gezien worden uit welke antwoorden op welke vragen deze analyse voortkomt.
- Het genereren van specifieke rekenproblemen die de hypothese kunnen bevestigen of verwerpen.

####Classes####

######Activities######
- MainActivity - hier kan de gebruiker kiezen welke vorm van rekenen behandeld wordt.
- RekenActivity - hier zal de gebruiker (tien) rekenproblemen oplossen.
- HypotheseActivity - hier zal de gebruiker informatie krijgen over de huidige hypothese. Een gebruiker kan meer informatie krijgen door op mogelijke fouten te drukken. Ook zal er een simpele grafiek te zien zijn met de waarschijnlijkheid van elke fout.

######Eigen Classes######
- UICreator - een class die de volledige UI van een aantal activities genereert.
    - void setDisplayMetrics()
    - int getBlockAmount() - geeft het aantal losse nummers waaruit het langste getal bestaat
    - int getDisplayWidth()
    - int getDisplayHeight()
    - void createProblemLayout() - creëert een RelativeLayout waar het probleem weergegeven wordt
    - void createTextView(int amount, int first, int second) - creëert een TextView waar het probleem weergegeven wordt
    - TextView createAnswerView(int amount, int position) - creëert een TextView dat aangepast wordt als er een antwoord ingevoerd wordt
    - void addAnswerCircles(int amount) - creëert 
    - Button addNumberButton(int number)
    - Button createButton(String string, int x, int y, int width, int height)
    - int blockAmount(int first, int second, int manipulation)
    - int[] numberBreaker(int number)
- AnalyzeAnswers - een class die de antwoorden uit RekenActivity analyseert.
    -void setDisplayMetrics()
    -int getBlockAmount()
    -int getDisplayWidth()
    -int getDisplayHeight()
- GenerateProblems - een class die problemen genereert met een bepaalde bewerking. Na de eerste iteratie van de app zal deze problemen genereren om een hypothese te testen.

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

####API's en frameworks####

####Data sources####