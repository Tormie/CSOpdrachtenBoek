# Opdrachtenboek C++ SDG

*So you want to be a programmer*

```cpp
#include <iostream>
#include <vector>
#include <string>

int main() {
    std::vector<std::string> stappen = {"Variabelen", "Loops", "OOP", "Rogue"};
    std::cout << "Welkom bij C++!\n";
    for (const auto& stap : stappen) {
        std::cout << "-> " << stap << '\n';
    }
    return 0;
}
```

# Inhoudsopgave
- [Vooraf](#vooraf)
- [Cheat Sheet](#cheat-sheet)
- [Opdrachten](#opdrachten)
  - [Console Schrijven](#console-schrijven)
  - [Console Lezen](#console-lezen)
  - [Basis Variabelen](#basis-variabelen)
  - [Bewerkingen met Variabelen](#bewerkingen-met-variabelen)
  - [Casting en Conversie](#casting-en-conversie)
  - [Beslissingen](#beslissingen)
  - [Arrays & Vectors](#arrays--vectors)
  - [Clean Code](#clean-code)
  - [While Loops](#while-loops)
  - [For Loops](#for-loops)
  - [Do While Loops](#do-while-loops)
  - [Combinatie Opdrachten](#combinatie-opdrachten)
  - [Functies](#functies)
  - [Basis OOP](#basis-oop)
  - [OOP Advanced](#oop-advanced)
  - [Challenges](#challenges)
    - [Probleemoplossen](#probleemoplossen)
    - [Games](#games)
    - [De Ultieme Uitdaging!](#de-ultieme-uitdaging)

# Vooraf

Dit boek is bedoeld om per thema te oefenen na de reguliere leerroute. Gebruik de kennis die je al hebt opgedaan, ook als het bijbehorende thema verderop staat. Kies opdrachten die passen bij wat je wilt oefenen of volg de selectie van je docent.

* Maak een C++ Console Applicatie in Visual Studio 2022, CLion of VS Code (met `g++` / `clang++`, bij voorkeur C++17 of C++20).
* Maak een GitHub repository en deel deze met je docent.
* Geef door middel van commentaar (`//` of `/* ... */`) aan bij welke opdracht het stukje code hoort.
* Commit aan het eind van je lesdag/uur al je changes zodat ik ze kan nakijken en eventueel feedback geven.
* Zorg ervoor dat je de gehele projectmap gezipt inlevert (of via GitHub, afhankelijk van de instructie).
* Opdrachten met een `*` of `**` zijn extra uitdagend.

Gebruik binnen je repository een apart uitvoerbaar bestand of project per opdracht of per reeks die op elkaar voortbouwt. Zet experimenten met opzettelijke compileer- of uitvoerfouten apart, zodat je andere opdrachten kunt blijven uitvoeren.

# Cheat Sheet

```cpp
#include <iostream>
#include <string>
#include <vector>

// Functie declaratie
std::string groet(const std::string& naam) {
    return "Hallo, " + naam + "!";
}

int main() {
    // Dit is een regel commentaar
    /* Dit is een blok commentaar */

    // Variabelen met vaste types
    std::string naam = "Jan";
    int leeftijd = 20;
    double lengte = 1.82;
    bool isStudent = true;
    std::vector<int> cijfers = {7, 8, 9};

    // Output naar console
    std::cout << "Hallo wereld!\n";

    // Input lezen van console
    std::string invoer;
    std::cout << "Voer je naam in: ";
    std::getline(std::cin, invoer);

    // If / Else
    if (leeftijd >= 18) {
        std::cout << "Volwassen\n";
    } else {
        std::cout << "Minderjarig\n";
    }

    return 0;
}
```

# Opdrachten

Zorg ervoor dat het volgende stuk code ten minste in je applicatie staat (`main.cpp`):

```cpp
#include <iostream>

int main() {
    std::cout << "Hello World!\n";
    return 0;
}
```

## Console Schrijven

Je oefent met tekst afdrukken, regeleinden en consoleopmaak.

1. Gebruik drie keer `std::cout` (met `\n` of `std::endl`) om `"Hello World!"` naar het scherm te schrijven.
2. Gebruik drie keer achter elkaar `std::cout << "Hello World!";` zonder `\n` of `std::endl`.
3. Wat is het verschil? Zet je antwoord in een regel commentaar (`//`).
4. In moderne terminals kun je kleuren instellen met **ANSI escape codes**. Gebruik een ANSI-achtergrondkleur (bijvoorbeeld `"\033[44m"` voor blauw en `"\033[0m"` om te resetten) om de achtergrondkleur van je console te veranderen. Gebruik hierna een `std::cout` om dit te laten zien.
5. Gebruik een ANSI-tekstkleur (bijvoorbeeld `"\033[33m"` voor geel en `"\033[0m"` om te resetten) om de tekstkleur van je console te veranderen. Gebruik hierna een `std::cout` om dit te laten zien.
6. Schrijf een stukje code dat `"Hello World"` naar het scherm schrijft met voor beide woorden een andere achtergrondkleur en tekstkleur (via ANSI escape codes). De tekst moet op één regel staan. Reset de kleuren aan het einde.
7. `**` Schrijf een functie met als parameters twee kleuren (bijvoorbeeld ANSI-kleurcodes) en een `std::string`. Deze functie schrijft de string tekst weg naar de console met de opgegeven kleuren en reset daarna de kleuren (`"\033[0m"`).

## Console Lezen

Je oefent met invoer lezen, opslaan en omzetten naar een geschikt type.

8. Lees gebruikersinvoer met `std::getline(std::cin, ...)`. Maak een `std::string`-variabele `userName` aan.
9. Schrijf een stukje code dat de gebruiker om zijn naam vraagt.
10. Sla de invoer van de gebruiker op in de variabele `userName`.
11. Geef ter controle de inhoud van de variabele `userName` weer in de console.
12. Lees de leeftijd eerst als tekst met `std::getline`. Maak een `int`-variabele `userAge` en gebruik `std::stoi()` om geldige invoer om te zetten.
13. Schrijf een stukje code dat de gebruiker om zijn leeftijd vraagt.
14. Sla de invoer van de gebruiker op in de variabele `userAge` (let op het type).
15. `**` Schrijf een functie die de gebruiker om een getal vraagt. Vergelijk dit getal met een opgeslagen getal. Als het hier gelijk aan is, geef dan de gebruiker terug dat hij het goed heeft geraden.

## Basis Variabelen

Je oefent met waarden toekennen, wijzigen en het gedrag van variabelen zonder beginwaarde.

16. Declareer 5 variabelen: 1 `int`, 1 `std::string`, 1 `char`, 1 `float` en 1 `bool`.
17. Initialiseer deze 5 variabelen met een waarde.
18. Geef 2 van deze 5 variabelen een nieuwe waarde.
19. Schrijf de declaraties `int nieuwGetal;` en `int beginwaarde{0};` op. Voorspel welke variabele je direct kunt uitlezen.
20. Print alleen `beginwaarde` naar de console.
21. Leg in een regel commentaar uit waarom uitlezen van de ongeïnitialiseerde lokale `int` ongedefinieerd gedrag geeft.

## Bewerkingen met Variabelen

Je onderzoekt hoe operatoren zich gedragen bij getallen en tekst.

22. Declareer twee `char` variabelen en initialiseer deze met een cijfer als karakter (bijvoorbeeld `'3'` en `'5'`).
23. Declareer een `int` variabele.
24. Tel de twee `char` variabelen bij elkaar op en sla het resultaat op in de `int` variabele.
25. Schrijf dit resultaat weg naar de console.
26. Wat is het resultaat? Is dit wat je verwachtte? Waarom wel/niet (ASCII)? Zet je antwoord in een regel commentaar.
27. Declareer twee `std::string` variabelen en geef deze een tekstwaarde.
28. Declareer een derde `std::string` variabele.
29. Tel de twee `std::string` variabelen bij elkaar op (`+`) en sla het resultaat op in de derde.
30. Schrijf dit resultaat weg naar de console.
31. Declareer drie `int` variabelen en initialiseer er twee (bijvoorbeeld `5` en `2`).
32. Sla de deling van de twee waarden op in de derde.
33. Schrijf het resultaat weg naar de console.
34. Is dit wat je verwacht (integer division)? Waarom wel/niet? Zet je antwoord in een regel commentaar.
35. Declareer twee `std::string` variabelen en een `int`.
36. Initialiseer één `std::string` en de `int` met een waarde.
37. Probeer de `int` bij de `std::string` op te tellen met `+` en sla het resultaat op in de niet-geïnitialiseerde string.
38. Wat gebeurt er? Hoe los je dit op met `std::to_string()`? Schrijf het werkende resultaat weg naar de console.
39. Zet je uitleg in een regel commentaar.

## Casting en Conversie

Je oefent met typeconversie en controleert wat er gebeurt bij ongeldige invoer.

40. Declareer een `int` (bijv. `65`), een `char` (bijv. `'A'`) en een `std::string` (bijv. `"42"`) en initialiseer deze met een standaardwaarde.
41. Gebruik de juiste vorm (casting of conversie) om deze waarden om te zetten op de volgende manier:
    - Maak een `char` variabele en zet de waarde van de `int` hierin met `static_cast<char>(...)`.
    - Maak een `int` variabele en zet de waarde van de `char` hierin met `static_cast<int>(...)`.
    - Maak een `int` variabele en zet de waarde van de `std::string` hierin met `std::stoi(...)`.
42. Declareer een `char` variabele en geef deze een cijfer als teken (bijv. `'7'`).
43. Zet deze waarde om in een `int` en `double` (let op het verschil tussen de ASCII-waarde en de cijferwaarde `c - '0'`). Schrijf deze waarden naar de console.
44. Declareer een `std::string` variabele en geef deze een decimaal getal als waarde (bijv. `"12.75"`).
45. Gebruik `std::stoi()` en `std::stod()` om deze waarde in een `int` en `double` te zetten. Schrijf deze waarden naar de console. Wat valt je op?
46. Declareer een `std::string` variabele en geef deze een woord als waarde (bijv. `"hallo"`).
47. Probeer met `std::stoi()` binnen een `try ... catch (const std::invalid_argument&)` blok deze waarde in een `int` om te zetten. Wat gebeurt er?
48. `*` Binaire getallen bestaan alleen uit `0` en `1`. Je kunt deze waarde opslaan in een `std::string`. Ga uit van een byte (8 bits), dit is dus bijvoorbeeld de string `"01101010"`.
    Schrijf een functie die van een gegeven `std::string` met 8 nullen en enen de decimale waarde berekent en naar de console schrijft. *(De meest rechter bit heeft de waarde 1, die daar links van 2, daar links van 4, etc.).*
49. `**` Laat de gebruiker een stuk tekst invoeren, sla dit op in een `std::string` variabele. Gebruik `try ... catch` met `std::stoi()` (of `std::istringstream`) om dit om te zetten in een `int`. Als dit lukt (en er geen ongeldige tekens overblijven) moet je programma aan de gebruiker teruggeven dat hij het goed gedaan heeft, anders dat hij het niet goed gedaan heeft.

## Beslissingen

Je oefent met vergelijkingen en kiest welk gedrag bij een invoerwaarde hoort.

50. Declareer een `int` variabele en geef deze een waarde.
51. Schrijf een `if`-statement dat controleert of deze `int` een bepaalde waarde heeft. Als dit waar is, schrijf dan `"Waar"` naar de console. Als het niet waar is, schrijf dan `"Niet waar"` naar de console.
52. Declareer een `std::string` variabele en een `char` variabele. Geef deze beide hetzelfde teken als waarde.
53. Schrijf een `if`-statement waarin je de `std::string` variabele met de `char` variabele vergelijkt. Als dit zo is, dan moet je programma `"Ze zijn gelijk"` naar de console schrijven. Is dit niet zo, dan moet je programma `"Ze zijn niet gelijk"` naar de console schrijven.
54. Lukt dit direct met `==`? Zo niet, wat moet je doen om dit wel te laten werken (bijv. `s.length() == 1 && s[0] == c` of `std::string(1, c) == s`)? Schrijf je `if`-statement zo dat dit goed werkt.
55. Vraag de gebruiker om een getal (van 1 t/m 12) in te voeren en sla deze op in een `int` variabele. Schrijf een `switch`-statement dat de gebruikersinvoer vergelijkt met alle opties van 1 t/m 12 en geef de gebruiker in de console terug welke maandnaam hierbij hoort.
56. `*` Schrijf een stukje code dat de gebruiker om invoer vraagt. Schrijf een `if`-statement die controleert of dit stukje tekst overeenkomt met een `std::string` variabele die je zelf hebt ingesteld. Zorg ervoor dat je code de gebruiker een antwoord geeft afhankelijk van de invoer.
57. `**` Declareer een `enum class Moves { Heal, Attack, Flee };` die minstens drie verschillende moves van het karakter van de gebruiker bevat. Schrijf de keuzes voor de gebruiker naar de console en vraag de gebruiker om een van de opties. Controleer eerst of de invoer overeenkomt met een van de opties, geef anders aan dat dit geen correcte invoer is. Als het correct is, gebruik dan een `switch`-statement op de `Moves` enum om een stukje 'flavor-tekst' naar de console te schrijven die bij die move past.

## Arrays & Vectors

Je oefent met vullen, doorlopen, zoeken en wijzigen in een verzameling.

*(Je kunt in C++ kiezen voor `std::array` / C-arrays of het flexibelere `std::vector` en functies uit `<algorithm>`).*

58. Maak een array (of `std::vector`) van 5 integers aan en vul deze met willekeurige waarden (`<random>` of `rand()`). Print vervolgens de waarden naar de console.
59. Maak een array/vector van 10 strings aan en vraag de gebruiker om de waarden in te voeren. Print vervolgens de waarden naar de console.
60. Maak een array/vector van 8 `double`s aan en vul deze met willekeurige waarden. Bereken vervolgens het gemiddelde van de waarden en print deze waarde naar de console.
61. Maak een array/vector van 7 `double`s aan en vraag de gebruiker om de waarden in te voeren. Bereken vervolgens de som van de waarden en print deze waarde naar de console.
62. Maak een array/vector van 6 strings aan en vraag de gebruiker om de waarden in te voeren. Gebruik vervolgens `std::sort()` (`<algorithm>`) om te sorteren en print de gesorteerde waarden naar de console.
63. Maak een array/vector van 9 integers aan en vul deze met willekeurige waarden. Gebruik vervolgens `std::reverse()` om de volgorde om te keren en print het resultaat naar de console.
64. Maak een array/vector van 10 `double`s aan en vraag de gebruiker om de waarden in te voeren. Gebruik vervolgens `std::find()` (en `std::distance()`) om te zoeken naar een specifieke waarde en print de index van de waarde naar de console.
65. Vul een `std::vector<char>` met vijf letters en maak hem leeg met `.clear()`. Toon de grootte voor en na. Gebruik je een vaste array, vul dan met `std::fill()` alle posities met `\0` en controleer dat de lengte gelijk blijft.
66. Maak een array/vector van 8 `bool`s aan en vul deze met willekeurige waarden. Gebruik `std::find()` (of `std::find_if()`) om te zoeken naar een specifieke waarde en print de gevonden waarde naar de console.
67. `*` Maak een 2D array (of 2D `std::vector`) van 3 rijen en 4 kolommen aan en vul deze met willekeurige waarden. Print vervolgens de waarden netjes naar de console.
68. `**` Maak een 2D array/vector van 5 rijen en 5 kolommen aan en vul deze met willekeurige waarden. Schrijf vervolgens een functie die de som van de waarden in de bovenste rij berekent en de som van de waarden in de onderste rij berekent. Print beide sommen naar de console. Daarnaast moet de functie ook de grootste waarde in de bovenste rij en de grootste waarde in de onderste rij retourneren (bijv. via `std::pair<int, int>`); print deze waarden ook naar de console.

## Clean Code

Je oefent met namen, parameters en verantwoordelijkheden die het doel van een functie duidelijk maken. Gebruik waar mogelijk een eerdere oplossing en controleer met dezelfde invoer of die na je aanpassing hetzelfde resultaat geeft.

69. Schrijf een functie die de lengte van een `std::string` controleert. Gebruik een zinvolle naam voor de functie, en maak gebruik van `.length()` / `.size()`.
70. Schrijf een functie die de eerste letter van een `std::string` uppercase maakt (bijv. met `std::toupper()` uit `<cctype>`). Gebruik zinvolle namen voor de functie en voor de parameter die de string ontvangt.
71. Schrijf een functie die twee getallen bij elkaar optelt. Gebruik zinvolle namen voor de functie en voor de parameters die de getallen ontvangen. Voeg ook een duidelijk commentaar toe dat de functie beschrijft.
72. Schrijf een functie die bepaalt of een getal even of oneven is. Gebruik zinvolle namen voor de functie en voor de parameter die het getal ontvangt. Voeg ook een duidelijk commentaar toe dat de functie beschrijft.
73. Schrijf een functie die de grootste waarde van drie getallen bepaalt. Gebruik zinvolle namen voor de functie en voor de parameters die de getallen ontvangen.
74. Schrijf een functie die een `std::vector<int>` sorteert van klein naar groot. Gebruik zinvolle namen voor de functie en voor de parameter (gebruik een reference `&`!). Maak gebruik van `std::sort()`.
75. Schrijf een functie die bepaalt of een `std::string` een palindroom is. Gebruik zinvolle namen voor de functie en voor de parameter die de string ontvangt. Voeg ook een duidelijk commentaar toe dat de functie beschrijft.
76. Schrijf een functie die de som van alle even getallen in een `std::vector<int>` bepaalt. Gebruik zinvolle namen voor de functie en voor de parameter die de vector ontvangt.

## While Loops

Je oefent met herhalen zolang een voorwaarde geldt en met het verwerken van een reeks invoerwaarden.

77. Gebruik een `while`-loop om alle even getallen tussen 0 en 20 te printen.
78. Laat de gebruiker een getal invoeren en gebruik een `while`-loop om alle getallen af van dat getal tot 0 te printen.
79. Gebruik een `while`-loop om de tafel van 5 te printen, beginnend bij 5 en eindigend bij 50.
80. Laat de gebruiker een woord invoeren en print elk karakter in het woord af, in omgekeerde volgorde, door middel van een `while`-loop.
81. Laat de gebruiker een getal invoeren en bereken de som van alle getallen van 1 tot dat getal, door middel van een `while`-loop.
82. Laat de gebruiker een woord invoeren en controleer door middel van een `while`-loop of het een palindroom is.
83. Laat de gebruiker een getal invoeren en bepaal door middel van een `while`-loop of het een priemgetal is.
84. Lees getallen met een `while`-loop tot de gebruiker `-1` invoert. Toon het grootste en kleinste getal zonder de stopwaarde mee te tellen. Toon `Geen getallen ingevoerd` als de eerste invoer `-1` is. Bij `4, 9, 2, -1` verwacht je `9` als grootste en `2` als kleinste.
85. Lees getallen met een `while`-loop tot de gebruiker `-1` invoert. Toon het gemiddelde zonder de stopwaarde mee te tellen. Toon `Geen getallen ingevoerd` als de eerste invoer `-1` is. Bij `2, 3, -1` verwacht je `2,5` of `2.5`, afhankelijk van de weergave van decimalen.
86. Laat de gebruiker een getal invoeren en print alle Fibonacci-getallen tot dat getal af door middel van een `while`-loop.

## For Loops

Je oefent met tellers, grenzen en het doorlopen van tekst en verzamelingen.

87. Schrijf een `for`-loop die van 1 tot en met 10 telt en ieder getal afdrukt.
88. Schrijf een `for`-loop die van 10 tot en met 1 telt en ieder getal afdrukt.
89. Schrijf een `for`-loop die alle even getallen van 2 tot en met 20 afdrukt.
90. Schrijf een `for`-loop die de tafel van 7 afdrukt tot en met 70.
91. Schrijf een `for`-loop die de som van alle getallen van 1 tot en met 100 berekent en print het resultaat met `std::cout << sum << '\n';`.
92. Schrijf een `for`-loop die alle letters van het woord `"hello"` afdrukt.
93. Schrijf een `for`-loop die alle getallen tussen twee door de gebruiker ingevoerde getallen afdrukt.
94. Schrijf een `for`-loop die de grootste waarde in een array/vector van integers vindt.
95. Schrijf een `for`-loop die alle elementen van een array/vector van strings afdrukt.
96. Schrijf een `for`-loop die alle oneven getallen tussen twee door de gebruiker ingevoerde getallen afdrukt.

## Do While Loops

Je oefent met invoer die je minstens één keer opvraagt. Kies bij vergelijkbare bereikcontroles (leeftijd, 1–100 en 1–10) één variant als je zelfstandig oefent.

97. Gebruik een `do-while`-loop om de gebruiker om een getal te vragen totdat hij/zij een even getal invoert.
98. Gebruik een `do-while`-loop om de gebruiker om zijn/haar leeftijd te vragen totdat hij/zij een getal tussen 18 en 99 invoert.
99. Gebruik een `do-while`-loop om de gebruiker om zijn/haar naam te vragen totdat hij/zij een naam invoert die korter is dan 10 letters.
100. Gebruik een `do-while`-loop om de gebruiker om een wachtwoord te vragen totdat hij/zij het correcte wachtwoord invoert.
101. Gebruik een `do-while`-loop om de gebruiker om een getal te vragen totdat hij/zij een getal invoert dat tussen 1 en 100 ligt.
102. Gebruik een `do-while`-loop om de gebruiker om zijn/haar adres te vragen totdat hij/zij een adres invoert dat langer is dan 20 letters.
103. Gebruik een `do-while`-loop om de gebruiker om een cijfer te vragen totdat hij/zij een getal invoert dat tussen 1 en 10 ligt.
104. Gebruik een `do-while`-loop om de gebruiker om zijn/haar telefoonnummer te vragen totdat hij/zij een geldig telefoonnummer invoert.
105. Gebruik een `do-while`-loop om de gebruiker om zijn/haar e-mailadres te vragen totdat hij/zij een geldig e-mailadres invoert.
106. Gebruik een `do-while`-loop om de gebruiker om een getal te vragen totdat hij/zij een negatief getal invoert.

## Combinatie Opdrachten

Je oefent met meerdere technieken in één programma. Controleer bij opdrachten met `stop` eerst of de gebruiker wil stoppen voordat je de invoer omzet naar een getal.

107. Schrijf een programma dat de gebruiker vraagt om zijn/haar naam in te voeren en vervolgens begroet met `"Hallo [naam]!"`. Als de gebruiker `"stop"` invoert, stopt het programma.
108. Schrijf een programma dat de gebruiker vraagt om een getal in te voeren en controleert of het getal groter is dan 10. Als dit het geval is, moet het programma `"Het getal is groter dan 10"` afdrukken, anders moet het programma `"Het getal is kleiner of gelijk aan 10"` afdrukken. Het programma moet blijven vragen om nieuwe getallen totdat de gebruiker `"stop"` invoert.
109. Schrijf een programma dat de gebruiker vraagt om zijn/haar leeftijd in te voeren en controleert of hij/zij oud genoeg is om alcohol te drinken. Als de gebruiker 18 jaar of ouder is, moet het programma `"Je bent oud genoeg om alcohol te drinken"` afdrukken, anders moet het programma `"Je bent te jong om alcohol te drinken"` afdrukken. Het programma moet blijven vragen om nieuwe leeftijden totdat de gebruiker `"stop"` invoert.
110. Schrijf een programma dat de gebruiker vraagt om zijn/haar naam in te voeren en controleert of deze overeenkomt met een vooraf gedefinieerde lijst van namen. Als de naam overeenkomt met een naam in de lijst, moet het programma `"Welkom [naam]!"` afdrukken, anders moet het programma `"Je bent niet welkom hier"` afdrukken. Het programma moet blijven vragen om nieuwe namen totdat de gebruiker `"stop"` invoert.
111. Schrijf een programma dat de gebruiker vraagt om zijn/haar favoriete kleur in te voeren en vervolgens controleert of deze overeenkomt met een vooraf gedefinieerde lijst van kleuren. Als de kleur overeenkomt met een kleur in de lijst, moet het programma `"Mijn favoriete kleur is ook [kleur]"` afdrukken, anders moet het programma `"Ik hou niet van die kleur"` afdrukken. Het programma moet blijven vragen om nieuwe kleuren totdat de gebruiker `"stop"` invoert.
112. Schrijf een programma dat de gebruiker vraagt om 5 getallen in te voeren en deze in een array/vector opslaat. Het programma moet vervolgens de grootste waarde bepalen en afdrukken.
113. Schrijf een programma dat een array/vector van strings met 5 namen bevat. Het programma moet de gebruiker vragen om een naam in te voeren en controleren of deze in de lijst voorkomt. Als de naam voorkomt, moet het programma `"Ja, die naam zit in de lijst!"` afdrukken, anders moet het programma `"Nee, die naam zit niet in de lijst"` afdrukken.
114. Schrijf een programma dat een array/vector van integers met 10 getallen bevat. Laat de gebruiker de 10 getallen opgeven. Het programma moet het gemiddelde van de getallen berekenen en afdrukken.
115. Schrijf een programma dat een array/vector van integers met 10 getallen bevat. Laat de gebruiker de 10 getallen opgeven. Het programma moet alle getallen afdrukken die deelbaar zijn door 3.
116. Vraag om een geheel cijfer van 1 t/m 10 en zet het met een `switch`-statement om naar een letter. Gebruik deze indeling: 9–10 → A, 7–8 → B, 6 → C, 5 → D, 1–4 → F. Toon een foutmelding bij andere invoer.
117. Schrijf een programma dat de gebruiker vraagt om een getal in te voeren en vervolgens alle even getallen afdrukt tot het ingevoerde getal. Gebruik hiervoor een loop en een `if`-statement.
118. Schrijf een programma dat de gebruiker vraagt om een wachtwoord in te voeren. Het programma moet blijven vragen om een wachtwoord totdat de gebruiker het juiste wachtwoord invoert. Gebruik hiervoor een loop en een `if`-statement.
119. Schrijf een programma dat de gebruiker vraagt om 5 getallen in te voeren. Het programma moet vervolgens het grootste en het kleinste getal afdrukken. Gebruik hiervoor een loop, een `if`-statement en variabelen om de grootste en kleinste waarde bij te houden.
120. Schrijf een programma dat de gebruiker vraagt om een cijfer tussen 1 en 7 in te voeren en vervolgens de corresponderende dag van de week afdrukt. Gebruik hiervoor een `switch`-statement.
121. Schrijf een programma dat de gebruiker vraagt om een getal tussen 1 en 10 in te voeren en vervolgens de tafel van vermenigvuldiging voor dat getal afdrukt. Gebruik hiervoor een loop en `std::cout` om de berekeningen af te drukken.

## Functies

Je oefent met functies aanroepen, resultaten teruggeven en waar mogelijk berekeningen scheiden van console-invoer.

122. Schrijf een functie genaamd `halloWereld()` die `"Hallo, Wereld!"` naar de console print.
123. Schrijf een functie genaamd `groetUser()` die de gebruiker vraagt om zijn/haar naam in te voeren en vervolgens een begroeting met die naam naar de console print.
124. Schrijf een functie genaamd `berekenSom()` die twee getallen van de gebruiker vraagt en de som van deze getallen berekent en naar de console print.
125. Schrijf een functie genaamd `berekenGemiddelde()` die een reeks getallen van de gebruiker vraagt (opgeslagen in een `std::vector`) en het gemiddelde van deze getallen berekent en naar de console print.
126. Schrijf een functie genaamd `isEven()` die een getal van de gebruiker vraagt en controleert of het getal even is. De functie moet `true` teruggeven (`bool`) als het getal even is en `false` als het getal oneven is.
127. Schrijf een functie genaamd `faculteit()` die een getal van de gebruiker vraagt en de faculteit van dat getal berekent en naar de console print.
128. Schrijf een functie genaamd `omkeerString()` die een woord van de gebruiker vraagt en de omgekeerde versie van dat woord naar de console print.
129. Schrijf een functie genaamd `isPalindroom()` die een woord van de gebruiker vraagt en controleert of het woord een palindroom is. De functie moet `true` teruggeven als het woord een palindroom is en `false` als dat niet het geval is.
130. Schrijf een functie genaamd `berekenMacht()` die twee getallen van de gebruiker vraagt, waarbij het eerste getal de basis is en het tweede getal de exponent. De functie moet de waarde van de basis tot de macht exponent berekenen en naar de console printen.
131. Schrijf een functie genaamd `schrijfTafel()` die een getal van de gebruiker vraagt en de vermenigvuldigingstafel van dat getal afdrukt naar de console.

## Basis OOP

Je oefent met objecten maken, hun toestand en gedrag modelleren en objecten laten samenwerken.

132. Maak een class genaamd `Persoon` met attributen zoals `naam`, `leeftijd` en `geslacht` (en een constructor). Schrijf vervolgens code om een object van deze class te maken en de eigenschappen in de console af te drukken.
133. Breid de `Persoon` class uit met een methode genaamd `groet()`, die een begroeting afdrukt met de naam van de persoon. Maak een object van deze class en roep de `groet()` methode aan.
134. Maak een class genaamd `Rechthoek` met eigenschappen zoals `lengte` en `breedte`. Voeg een methode toe genaamd `berekenOppervlak()` die de oppervlakte van de rechthoek berekent en retourneert. Test de methode met verschillende lengtes en breedtes.
135. Creëer een class genaamd `BankRekening` met eigenschappen zoals `rekeningnummer`, `naam` en `saldo`. Voeg methoden toe voor het storten en opnemen van geld van de rekening. Test de methoden met enkele transacties.
136. Maak een class genaamd `Student` die overerft van de `Persoon` class (`class Student : public Persoon`). Voeg een extra eigenschap toe genaamd `studentnummer` en een methode genaamd `toonInfo()` die zowel de eigenschappen van de `Persoon` class als het `studentnummer` afdrukt.
137. Maak een class genaamd `Auto` met eigenschappen zoals `merk`, `model` en `bouwjaar`. Schrijf code om een `std::vector<Auto>` te maken en deze in de console af te drukken.
138. Maak een class genaamd `Rekenmachine` met een statische methode genaamd `optellen()` (`static int optellen(int a, int b)`) die twee getallen optelt en het resultaat retourneert. Gebruik de methode (`Rekenmachine::optellen(...)`) om de som van twee getallen af te drukken.
139. Maak een class genaamd `Cirkel` met een eigenschap genaamd `straal` en een methode genaamd `berekenOmtrek()` die de omtrek van de cirkel berekent en retourneert (gebruik `std::numbers::pi` in C++20 of `3.141592653589793`). Test de methode met verschillende stralen.
140. Creëer een class genaamd `Product` met eigenschappen zoals `naam`, `prijs` en `beschikbaarheid`. Voeg een methode toe genaamd `checkBeschikbaarheid()` die controleert of het product op voorraad is. Test de methode met verschillende producten.
141. Maak een class genaamd `Bank` met een `std::vector<BankRekening>` als eigenschap. Voeg methoden toe voor het toevoegen en verwijderen van bankrekeningen aan de lijst, evenals een methode om alle bankrekeningen af te drukken. Test de methoden met enkele bankrekeningen.

## OOP Advanced

Je oefent met gedrag overschrijven in subklassen. Roep dezelfde methode aan op twee verschillende subklassen en controleer het verschil in resultaat.

142. Maak een class genaamd `Medewerker` met eigenschappen zoals `naam`, `salaris` en een `virtual` methode genaamd `berekenBonus()` die een bonus voor de werknemer berekent op basis van het salaris. Maak vervolgens subklassen zoals `Manager` en `Developer` die de `berekenBonus()` methode overschrijven (`override`) om een specifieke bonusberekening te implementeren.
143. Maak een class genaamd `Voertuig` met eigenschappen zoals `merk`, `model` en een `virtual` methode genaamd `startMotor()` die aangeeft dat het voertuig is gestart. Maak vervolgens subklassen zoals `Auto` en `Motor` die de `startMotor()` methode overschrijven (`override`) om specifieke startgedragingen te implementeren.
144. Maak een class genaamd `Persoon` met eigenschappen zoals `naam` en `leeftijd` en een `virtual` methode genaamd `introduceer()` die de persoon introduceert door naam en leeftijd af te drukken. Maak vervolgens subklassen zoals `Student` en `Leraar` die de `introduceer()` methode overschrijven (`override`) om specifieke introducties voor die rollen te implementeren.
145. Maak een class genaamd `BankRekening` met eigenschappen zoals `rekeningNummer`, `balans` en een `virtual` methode genaamd `opnemen()` die een bedrag van de balans aftrekt. Maak vervolgens subklassen zoals `SpaarRekening` en `BetaalRekening` die de `opnemen()` methode overschrijven (`override`) om specifieke validatie of gedragingen toe te voegen.
146. Maak een class genaamd `GameCharacter` met eigenschappen zoals `name` en `health` en implementeer een `virtual` methode genaamd `attack()` die aangeeft hoe het personage aanvalt. Maak vervolgens subklassen zoals `Warrior` en `Mage` die de `attack()` methode overschrijven (`override`) met hun eigen aanvalsmechanismen.
147. Maak een class genaamd `Game` met eigenschappen zoals `title` en `genre` en implementeer een `virtual` methode genaamd `playGame()` die aangeeft hoe het spel wordt gespeeld. Maak vervolgens subklassen zoals `PuzzleGame` en `ShooterGame` die de `playGame()` methode overschrijven (`override`) met hun eigen speelstijl.

## Challenges

### Probleemoplossen

Je oefent met een probleem opdelen en je oplossing controleren met voorbeeldinvoer.

1. Schrijf een functie `std::vector<int> priemZoeker(int n)` die alle priemgetallen van 1 t/m `n` teruggeeft. Een priemgetal is groter dan 1 en heeft precies twee positieve delers. Voor `n = 10` verwacht je `[2, 3, 5, 7]`.
2. Schrijf een functie `std::string keerOm(const std::string& s)` die de positie van de woorden in de string omkeert. (`"Hallo mijn naam is Niels"` wordt dan: `"Niels is naam mijn Hallo"`).
3. Schrijf een functie `bool uniekeTekens(const std::string& s)` die aangeeft of een gegeven string enkel unieke tekens bevat (niet één teken mag vaker dan 1x voorkomen). Laat de functie een `bool` teruggeven die aangeeft of de invoer hieraan voldoet of niet.
4. Schrijf een functie `gemiddeldeVinder(const std::vector<int>& x)` die van de invoer het gemiddelde en de modus teruggeeft (bijvoorbeeld via `std::pair<double, int>`). *(De modus is de waarde die het vaakst voorkomt in de lijst).*
5. Schrijf een functie `int fibonacci(int x)` die het `x`'de getal in de Fibonacci-reeks weergeeft. *(De Fibonacci-reeks is een reeks getallen waar ieder getal de optelling van zijn twee voorgangers is – de reeks begint met 0 en 1. Begin van de reeks: 0, 1, 1, 2, 3, 5, 8, etc. Laat je functie de waarde berekenen, geef dus niet een hardcoded reeks op).*
6. Schrijf een functie `void pascalDriehoek(int x)` die een Pascaldriehoek van hoogte `x` op het scherm schrijft. *(Een Pascaldriehoek is een driehoeksweergave van verschillende cijferwaarden. De driehoek begint altijd met een enkele 1 bovenaan. Alle waarden daaronder zijn de optellingen van hun linker en rechter bovenbuur. Zie afbeelding).*
   ![Pascal Triangle](https://github.com/Tormie/CSOpdrachtenBoek/blob/main/PascalTriangle.png)
7. Schrijf een functie `std::vector<std::string> anagram(const std::string& s)` die in de gegeven string `s` kijkt of er woorden in staan die een anagram van elkaar zijn. Laat de functie deze woorden teruggeven. *(Een anagram is een woord dat uit dezelfde letters bestaat als het woord waarmee vergeleken wordt).* Voorbeeld: `"Het bezoeken van deze engte stond hem erg tegen."`
8. Schrijf een functie `void rekenWonder()` die alle mogelijkheden om `+` en `-` (of niets) tussen een rij van de getallen 1 t/m 9 berekent (en weergeeft) waarbij het resultaat `100` is. *(Voorbeeld: `1+2+3-4+5+6+78+9=100`).*
9. Schrijf een functie `void stringFramed(const std::string& s)` die alle woorden van een string op een losse regel en het totaal omkaderd weergeeft. *(Voorbeeld: `"Hallo wereld in een lijst"`).*
   ![HW framed](https://github.com/Tormie/CSOpdrachtenBoek/blob/main/HW%20framed.png)
10. Schrijf een functie `std::vector<int> schrikkelJaar(int x)` die de `x` eerstvolgende schrikkeljaren weergeeft.
11. Schrijf een functie `std::vector<int> losseCijfers(int x)` die alle cijfers waaruit het getal `x` bestaat als losse waarden in een vector teruggeeft. *(Voorbeeld: `losseCijfers(2345)` = `{2, 3, 4, 5}`).*
12. Schrijf een functie `std::string intNaarBinair(int x)` die van een integer waarde een string maakt die zijn binaire waarde weergeeft. *(Voorbeeld: `intNaarBinair(5)` = `"101"`).*
13. Schrijf een functie `int binairNaarInt(const std::string& b)` die van een string-weergave van een binair getal de integer waarde uitrekent en weergeeft.

### Games

Je combineert invoer, spelregels en toestand in een speelbaar keuzeproject.

Voor alle hier te maken games geldt dat deze games in een loop moeten draaien. De game moet de speler om zijn naam vragen en deze gedurende de hele game onthouden. De game moet na ieder potje de speler vragen of hij nog een keer wil spelen. Als dit zo is dan mag de game niet afgesloten worden, maar moet deze een interne oplossing hebben om het proces te herstarten. De spellen moeten voldoende communicatief zijn naar de speler, zodat deze op alle mogelijke momenten doorheeft wat er precies gebeurt.

1. Maak **Steen-Papier-Schaar** waarin je het tegen de computer opneemt.
2. Maak **Boter, Kaas en Eieren** waarin je het tegen de computer of een andere speler opneemt. Zorg voor een visuele weergave van het speelveld.
3. Maak een **dobbelspel** waarin je het aantal te gooien dobbelstenen kunt kiezen. Speel het tegen de computer of een andere speler. Degene met het hoogste totaal aantal ogen wint.
4. Maak **Mastermind** voor één speler. Laat de speler in maximaal tien beurten een code van vier cijfers raden. Sta herhaalde cijfers en een nul aan het begin toe. Tel eerst de cijfers op de juiste plek. Vergelijk daarna alleen de overgebleven cijfers en tel ieder voorkomen hoogstens één keer. Bij code `1123` en poging `1111` zijn twee cijfers goed geplaatst en nul cijfers goed maar verkeerd geplaatst.
5. Maak **Blackjack (21en)** tegen de computer als deler. Bouw een basisronde met twee beginkaarten per deelnemer, trekken of passen en een deler die trekt bij een totaal onder 17. Plaatjes tellen als 10 en een aas telt als 11, of als 1 als dat nodig is om onder of op 21 te blijven. Gaat de speler boven 21, dan wint de deler direct. Gaat alleen de deler boven 21, dan wint de speler. In de overige gevallen wint het hoogste totaal en bij gelijke stand is het gelijkspel. Splitsen, verdubbelen en inzetten zijn uitbreidingen.
6. Maak **Memory** voor een of meer spelers, zorg voor een duidelijke grafische (ASCII/console) weergave en volg de spelregels.
7. Maak **Lingo** met een lijst van vijfletterwoorden. Geef vóór de eerste poging één letter op de juiste plek prijs en laat de speler maximaal vijf keer raden. Markeer eerst alle juiste letters op de juiste plek. Tel daarna per letter alleen de overgebleven exemplaren uit het doelwoord. Bij doelwoord `appel` en poging `papal` staan de derde en vijfde letter goed, zijn de eerste twee letters juist maar verkeerd geplaatst, en telt de vierde letter niet mee.
8. Maak **Zeeslag** tegen de computer. Bouw eerst een speelbare versie met één schip per speler, afwisselende beurten, een melding bij raak of mis en een duidelijke winnaar. Breid het spel daarna uit met meerdere schepen, willekeurige plaatsing bij de computer en vrije plaatsing voor de speler. Laat de computer na een treffer proberen het schip af te maken op basis van zijn eerdere schoten.

### De Ultieme Uitdaging!

Je combineert de thema’s uit het boek in een groter keuzeproject.

Het uitvoeren van deze opdracht vraagt een goede algemene kennis van het programmeren in C++ (of een andere OOP-taal). Zorg ervoor dat je alles goed scheidt en iedere class zijn eigen header- (`.hpp`/`.h`) en source-bestand (`.cpp`) geeft. Het is essentieel dat je met classes werkt (eventueel met smart pointers zoals `std::unique_ptr` voor polymorfisme) en het gebruik van `enum class` kan ook handig zijn.

Benodigde kennis: datatypen, expressies, operatoren, beslissingen, strings, loops, functies, arrays/`std::vector`, classes, overerving (`virtual`/`override`), file system (`<fstream>` / `<filesystem>`).

**De opdracht:**
Maak een game die gebaseerd is op de oorspronkelijke **Rogue (1980)**. In deze game moet er iedere keer dat je speelt een willekeurig level gegenereerd worden. Als speler is je doel alle vijanden in het level te verslaan om vervolgens in een nieuw level geplaatst te worden. Door vijanden te verslaan krijg je XP en eventueel gold en items. Na een x-aantal levels krijg je een store waar je items kunt kopen die je character sterker maken. Zorg dus voor een werkbare character en inventory implementatie.

![Rogue Screenshot](https://github.com/Tormie/CSOpdrachtenBoek/blob/main/Rogue_Screenshot.png)

**Mechanics:**
Als speler beweeg je je door de kamer met de pijltjestoetsen *(tip: op Windows kun je `_getch()` uit `<conio.h>` gebruiken en op Linux/macOS `termios` om direct toetsaanslagen zonder Enter te lezen)*. Je beweegt een vakje per keer. Iedere keer als je beweegt, bewegen de vijanden (die je gezien hebben) naar je toe of vallen je aan als dat mogelijk is.
Als je naar een vakje beweegt waar zich een vijand bevindt, dan val je deze vijand aan met het wapen dat je character op dat moment in zijn hand(en) heeft.

**Layout:**
De gegenereerde levels moeten `64` bij `32` karakters zijn, daarnaast moet er wat ruimte zijn voor een rudimentaire GUI die de eigenschappen van je character weergeeft. Zorg ervoor dat de buitenrand van de kamer een duidelijke muur is, en dat het GUI-deel goed te onderscheiden is van de rest.
Gebruik alleen ASCII-tekens voor de visuele weergave (eventueel aangevuld met ANSI-kleuren). Kies duidelijke karakters voor je speler en voor vijanden en pickups.

Bouw eerst een speelbare ronde op een vast speelveld met beweging, muren, één vijand en een duidelijke win- of verliestoestand. `W`, `A`, `S`, `D` met Enter volstaat voor deze eerste versie. Voeg daarna willekeurige levels en de overige systemen toe. Een level is bruikbaar als de speler en vijanden op vrije vakjes starten en de speler alle vijanden kan bereiken. Gebruik voor de GUI een leesbare statusweergave in de console.

**Vereisten:**
* Menuscherm
* Random (bruikbare) levels van 64x32 characters
* GUI
* Speler class met XP, health, inventory
  * Optioneel: ras
  * Optioneel: klasse
  * Optioneel: stats (`str`, `dex`, `int`, etc.)
* Enemy class
* XP en leveling systeem
* Inventory en items systeem
* Shop
* Optioneel: ranged/magic systeem
