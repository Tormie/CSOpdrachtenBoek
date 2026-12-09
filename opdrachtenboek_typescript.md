# Opdrachtenboek TypeScript SDG

*So you want to be a programmer*

```typescript
const stappen: string[] = ["Variabelen", "Loops", "OOP", "Rogue"];

function toonStart(onderwerpen: string[]): void {
    console.log("Welkom bij TypeScript!");
    for (const onderwerp of onderwerpen) {
        console.log(`-> ${onderwerp}`);
    }
}

toonStart(stappen);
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
  - [Arrays](#arrays)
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
* Installeer Node.js (LTS) en TypeScript in je project (`npm init -y`, `npm install -D typescript tsx @types/node`, en `npx tsc --init` met `"strict": true` in `tsconfig.json`).
* Voer je `.ts`-bestanden direct uit via de terminal met `npx tsx bestandsnaam.ts` (of compileer met `npx tsc` en draai `node dist/bestandsnaam.js`).
* Maak een GitHub repository en deel deze met je docent.
* Voeg alle gemaakte opdrachten toe aan hetzelfde project (bijvoorbeeld georganiseerd in mappen of per hoofdstuk een `.ts`-bestand).
* Geef door middel van commentaar (`//` of `/* ... */`) aan bij welke opdracht het stukje code hoort.
* Commit aan het eind van je lesdag/uur al je changes zodat ik ze kan nakijken en eventueel feedback geven.
* Zorg ervoor dat je de gehele projectmap gezipt inlevert (of via GitHub, afhankelijk van de instructie).
* Opdrachten met een `*` of `**` zijn extra uitdagend.

# Cheat Sheet

```typescript
// Dit is een regel commentaar

/*
 * Dit is een blok commentaar
 */

// Variabelen met expliciete type annotations
const naam: string = "Jan";
let leeftijd: number = 20;
const lengte: number = 1.82;
const isStudent: boolean = true;
const cijfers: number[] = [7, 8, 9];

// Output naar console (CLI)
console.log("Hallo wereld!");

// Input lezen in Node.js (met node:readline/promises)
import * as readline from "node:readline/promises";
const rl = readline.createInterface({ input: process.stdin, output: process.stdout });
const invoer: string = await rl.question("Voer iets in: ");
rl.close();

// If / Else
if (leeftijd >= 18) {
    console.log("Volwassen");
} else {
    console.log("Minderjarig");
}

// Functie met parameter- en return-type
function groet(naam: string): string {
    return `Hallo, ${naam}!`;
}
```

# Opdrachten

Zorg ervoor dat je een `.ts`-bestand aanmaakt (bijvoorbeeld `index.ts`) en dit uitvoert via de terminal met `npx tsx index.ts`:

```typescript
console.log("Hello World!");
```

## Console Schrijven

1. Gebruik drie keer `console.log()` om `"Hello World!"` naar het scherm te schrijven.
2. Gebruik drie keer achter elkaar `process.stdout.write("Hello World!");` (zonder `\n`).
3. Wat is het verschil tussen `console.log()` en `process.stdout.write()`? Zet je antwoord in een regel commentaar.
4. In de terminal kun je kleuren instellen met **ANSI escape codes**. Gebruik een ANSI-achtergrondkleur (bijvoorbeeld `"\x1b[44m"` voor blauw en `"\x1b[0m"` om te resetten) om de achtergrondkleur van je console te veranderen. Gebruik hierna een `console.log()` om dit te laten zien.
5. Gebruik een ANSI-tekstkleur (bijvoorbeeld `"\x1b[33m"` voor geel en `"\x1b[0m"` om te resetten) om de tekstkleur van je console te veranderen. Gebruik hierna een `console.log()` om dit te laten zien.
6. Schrijf een stukje code dat `"Hello World"` naar de console schrijft met voor beide woorden een andere achtergrondkleur en tekstkleur (via ANSI escape codes). De tekst moet op één regel staan. Reset de kleuren aan het einde.
7. `**` Schrijf een functie met als parameters twee kleuren (`string`) en een tekst (`string`). Deze functie schrijft de string tekst weg naar de console met de opgegeven kleuren en reset daarna de kleuren (`"\x1b[0m"`).

## Console Lezen

*(Tip: Gebruik voor terminal-invoer `node:readline/promises` met `await rl.question(...)`, of installeer `readline-sync` + `@types/readline-sync` voor synchrone invoer).*

8. Maak een `string` variabele `userName` aan.
9. Schrijf een stukje code dat de gebruiker om zijn naam vraagt.
10. Sla de invoer van de gebruiker op in de variabele `userName`.
11. Geef ter controle de inhoud van de variabele `userName` weer in de console.
12. Door middel van `parseInt()` of `Number()` kun je bepaalde tekst omzetten in een `number`. Maak een `number` variabele `userAge` aan.
13. Schrijf een stukje code dat de gebruiker om zijn leeftijd vraagt.
14. Sla de invoer van de gebruiker op in de variabele `userAge` (let op het type: `number`).
15. `**` Schrijf een functie die de gebruiker om een getal vraagt. Vergelijk dit getal met een opgeslagen getal. Als het hier gelijk aan is, geef dan de gebruiker terug dat hij het goed heeft geraden.

## Basis Variabelen

16. Declareer 5 variabelen met `let` en expliciete types: 1 `number` (geheel getal), 1 `string`, 1 `string` van één teken (karakter), 1 `number` (kommagetal) en 1 `boolean`. *(Let op: TypeScript heeft geen apart `int`, `float` of `char`-type).*
17. Initialiseer deze 5 variabelen met een waarde.
18. Geef 2 van deze 5 variabelen een nieuwe waarde.
19. Declareer een nieuwe `number` variabele zonder waarde (`let nieuwGetal: number;`).
20. Probeer deze variabele naar de console te schrijven (`console.log(nieuwGetal)`).
21. Wat zegt de TypeScript-compiler? Waarom gebeurt dit in `strict` mode? Zet je antwoord in een regel commentaar.

## Bewerkingen met Variabelen

22. Maak twee `string` variabelen aan en initialiseer deze elk met een cijfer als teken (bijvoorbeeld `"3"` en `"5"`).
23. Maak een derde variabele aan.
24. Tel de twee variabelen bij elkaar op met `+` en sla het resultaat op in de derde variabele.
25. Schrijf dit resultaat weg naar de console (toon ook `typeof`).
26. Wat is het resultaat en welk type heeft het? Wat gebeurt er als je in TypeScript `"5" - "3"` probeert? Zet je antwoord in een regel commentaar.
27. Maak twee `string` variabelen aan en geef deze een tekstwaarde (bijvoorbeeld `"Hallo "` en `"Wereld"`).
28. Maak een derde `string` variabele aan.
29. Plak de twee string variabelen bij elkaar op (`+` of template literal) en sla het resultaat op in de derde.
30. Schrijf dit resultaat weg naar de console.
31. Maak drie `number` variabelen aan en initialiseer er twee met een geheel getal (bijvoorbeeld `5` en `2`).
32. Sla de deling (`a / b`) van de twee waarden op in de derde.
33. Schrijf het resultaat weg naar de console.
34. Is dit wat je verwacht? Zet je antwoord in een regel commentaar.
35. Maak twee `string` variabelen en een `number` variabele aan.
36. Initialiseer één `string` met tekst (bijvoorbeeld `"Leeftijd: "`) en het `number` met een waarde.
37. Tel het `number` bij de `string` op (`+`) en sla het resultaat op in de andere `string` variabele.
38. Schrijf het resultaat weg naar de console.
39. Is dit wat je verwacht? Waarom staat TypeScript dit wél toe bij `+` (en niet bij `-`)? Zet je antwoord in een regel commentaar.

## Casting en Conversie

40. Maak een `number` (bijvoorbeeld `65`), een `string` met één letter (bijvoorbeeld `"A"`) en een `string` met een getal (bijvoorbeeld `"42"`) aan.
41. Gebruik de juiste functies om deze waarden om te zetten op de volgende manier:
    - Maak een `string` variabele en zet het getal om naar een ASCII-teken met `String.fromCharCode()`.
    - Maak een `number` variabele en zet de letter om naar een ASCII-code met `.charCodeAt(0)`.
    - Maak een `number` variabele en zet de waarde van de numerieke string hierin met `Number()` of `parseInt()`.
42. Maak een `string` variabele aan en geef deze een cijfer als waarde (bijvoorbeeld `"7"`).
43. Zet deze waarde om naar een geheel getal (`parseInt()`) en een kommagetal (`parseFloat()`). Schrijf deze waarden naar de console.
44. Maak een `string` variabele aan en geef deze een decimaal getal als waarde (bijvoorbeeld `"12.75"`).
45. Gebruik `parseInt()` en `parseFloat()` om deze waarde om te zetten. Schrijf beide resultaten naar de console. Wat valt je op?
46. Maak een `string` variabele aan en geef deze een woord als waarde (bijvoorbeeld `"hallo"`).
47. Probeer deze waarde met `Number()` of `parseInt()` om te zetten naar een `number` en controleer het resultaat met `Number.isNaN()`. Wat gebeurt er? *(Let op: een TypeScript type assertion zoals `woord as unknown as number` verandert de runtime-waarde niet!)*
48. `*` Binaire getallen bestaan alleen uit `0` en `1`. Je kunt deze waarde opslaan in een `string`. Ga uit van een byte (8 bits), dit is dus bijvoorbeeld de string `"01101010"`.
    Schrijf een functie die van een gegeven `string` met 8 nullen en enen de decimale waarde berekent (zonder `parseInt(str, 2)` te gebruiken) en naar de console schrijft. *(De meest rechter bit heeft de waarde 1, die daar links van 2, daar links van 4, etc.).*
49. `**` Laat de gebruiker een stuk tekst invoeren, sla dit op in een `string` variabele. Gebruik `Number()` in combinatie met `Number.isInteger()` (en/of `Number.isNaN()`) om te controleren of de invoer een geldig geheel getal is. Als dit lukt moet je programma aan de gebruiker teruggeven dat hij het goed gedaan heeft, anders dat hij het niet goed gedaan heeft.

## Beslissingen

50. Maak een `number` variabele aan en geef deze een waarde.
51. Schrijf een `if`-statement dat controleert of dit getal een bepaalde waarde heeft. Als dit waar is, schrijf dan `"Waar"` naar de console. Als het niet waar is, schrijf dan `"Niet waar"` naar de console.
52. Maak een `number` variabele (bijvoorbeeld `5`) en een `string` variabele (bijvoorbeeld `"5"`) aan met dezelfde zichtbare waarde.
53. Probeer in TypeScript de `number` variabele direct met `==` of `===` te vergelijken met de `string` variabele. Wat zegt TypeScript?
54. Hoe los je deze vergelijking op een nette manier op in TypeScript (bijvoorbeeld met `String(num) === str` of `num === Number(str)`)? Schrijf je `if`-statement zo dat dit goed werkt en `"Ze zijn gelijk"` / `"Ze zijn niet gelijk"` print.
55. Vraag de gebruiker om een getal (van 1 t/m 12) in te voeren en sla deze op als `number`. Schrijf een `switch`-statement dat de gebruikersinvoer vergelijkt met alle opties van 1 t/m 12 en geef de gebruiker in de console terug welke maandnaam hierbij hoort.
56. `*` Schrijf een stukje code dat de gebruiker om invoer vraagt. Schrijf een `if`-statement die controleert of dit stukje tekst overeenkomt met een `string` variabele die je zelf hebt ingesteld. Zorg ervoor dat je code de gebruiker een antwoord geeft afhankelijk van de invoer.
57. `**` Declareer een TypeScript `enum Moves` (`enum Moves { Heal = "heal", Attack = "attack", Flee = "flee" }`) die minstens drie verschillende moves van het karakter van de gebruiker bevat. Schrijf de keuzes voor de gebruiker naar de console en vraag de gebruiker om een van de opties. Controleer eerst of de invoer overeenkomt met een van de opties (`Object.values(Moves).includes(invoer as Moves)`), geef anders aan dat dit geen correcte invoer is. Als het correct is, gebruik dan een `switch`-statement op `Moves` om een stukje 'flavor-tekst' naar de console te schrijven die bij die move past.

## Arrays

58. Maak een `number[]` array van 5 gehele getallen aan en vul deze met willekeurige waarden (`Math.floor(Math.random() * ...)`). Print vervolgens de waarden van de array naar de console.
59. Maak een `string[]` array van 10 strings aan en vraag de gebruiker om de waarden in te voeren. Print vervolgens de waarden van de array naar de console.
60. Maak een `number[]` array van 8 kommagetallen aan en vul deze met willekeurige waarden. Bereken vervolgens het gemiddelde van de waarden in de array en print deze waarde naar de console.
61. Maak een `number[]` array van 7 kommagetallen aan en vraag de gebruiker om de waarden in te voeren. Bereken vervolgens de som van de waarden in de array en print deze waarde naar de console.
62. Maak een `string[]` array van 6 strings aan en vraag de gebruiker om de waarden in te voeren. Gebruik vervolgens de `.sort()` methode om de array te sorteren en print de gesorteerde array naar de console.
63. Maak een `number[]` array van 9 gehele getallen aan en vul deze met willekeurige waarden. Gebruik vervolgens de `.reverse()` methode om de array om te keren en print de omgekeerde array naar de console.
64. Maak een `number[]` array van 10 kommagetallen aan en vraag de gebruiker om de waarden in te voeren. Gebruik vervolgens de `.indexOf()` methode om te zoeken naar een specifieke waarde in de array en print de index van de waarde naar de console.
65. Maak een `string[]` array van 5 karakters (strings van 1 teken) aan en vul deze met willekeurige waarden. Maak vervolgens de array leeg (bijvoorbeeld met `arr.length = 0`) en print de lege array naar de console.
66. Maak een `boolean[]` array van 8 booleans aan en vul deze met willekeurige waarden. Gebruik vervolgens de `.find()` methode om te zoeken naar een specifieke waarde (`true` of `false`) in de array en print de gevonden waarde naar de console.
67. `*` Maak een 2D array (`number[][]`) van 3 rijen en 4 kolommen aan en vul deze met willekeurige waarden. Print vervolgens de waarden van de array netjes naar de console.
68. `**` Maak een 2D array (`number[][]`) van 5 rijen en 5 kolommen aan en vul deze met willekeurige waarden. Schrijf vervolgens een functie die de som van de waarden in de bovenste rij van de array berekent en de som van de waarden in de onderste rij van de array berekent. Print vervolgens beide sommen naar de console. Daarnaast moet de functie ook de grootste waarde in de bovenste rij en de grootste waarde in de onderste rij retourneren (bijvoorbeeld als tuple `[number, number]`); print deze waarden ook naar de console.

## Clean Code

69. Schrijf een functie die de lengte van een `string` controleert. Gebruik een zinvolle naam voor de functie, voeg parameter- en return-types toe, en maak gebruik van de `.length` property.
70. Schrijf een functie die de eerste letter van een `string` uppercase maakt (bijv. met `.charAt(0).toUpperCase() + str.slice(1)`). Gebruik zinvolle namen voor de functie en voor de parameter die de string ontvangt.
71. Schrijf een functie die twee getallen bij elkaar optelt. Gebruik zinvolle namen voor de functie en voor de parameters die de getallen ontvangen. Voeg ook een duidelijk TSDoc-commentaar (`/** ... */`) toe dat de functie beschrijft.
72. Schrijf een functie die bepaalt of een getal even of oneven is. Gebruik zinvolle namen voor de functie en voor de parameter die het getal ontvangt. Voeg ook een duidelijk commentaar toe dat de functie beschrijft.
73. Schrijf een functie die de grootste waarde van drie getallen bepaalt. Gebruik zinvolle namen voor de functie en voor de parameters die de getallen ontvangen.
74. Schrijf een functie die een `number[]` array sorteert van klein naar groot. Gebruik zinvolle namen voor de functie en voor de parameter die de array ontvangt. Maak gebruik van `.sort((a, b) => a - b)`.
75. Schrijf een functie die bepaalt of een `string` een palindroom is. Gebruik zinvolle namen voor de functie en voor de parameter die de string ontvangt. Voeg ook een duidelijk commentaar toe dat de functie beschrijft.
76. Schrijf een functie die de som van alle even getallen in een `number[]` array bepaalt. Gebruik zinvolle namen voor de functie en voor de parameter die de array ontvangt.

## While Loops

77. Gebruik een `while`-loop om alle even getallen tussen 0 en 20 te printen.
78. Laat de gebruiker een getal invoeren en gebruik een `while`-loop om alle getallen af van dat getal tot 0 te printen.
79. Gebruik een `while`-loop om de tafel van 5 te printen, beginnend bij 5 en eindigend bij 50.
80. Laat de gebruiker een woord invoeren en print elk karakter in het woord af, in omgekeerde volgorde, door middel van een `while`-loop.
81. Laat de gebruiker een getal invoeren en bereken de som van alle getallen van 1 tot dat getal, door middel van een `while`-loop.
82. Laat de gebruiker een woord invoeren en controleer door middel van een `while`-loop of het een palindroom is.
83. Laat de gebruiker een getal invoeren en bepaal door middel van een `while`-loop of het een priemgetal is.
84. Laat de gebruiker een reeks getallen invoeren door middel van een `while`-loop, totdat hij/zij `"-1"` invoert. Print vervolgens het grootste en kleinste getal af.
85. Laat de gebruiker een reeks getallen invoeren door middel van een `while`-loop, totdat hij/zij `"-1"` invoert. Bepaal vervolgens het gemiddelde van alle ingevoerde getallen.
86. Laat de gebruiker een getal invoeren en print alle Fibonacci-getallen tot dat getal af door middel van een `while`-loop.

## For Loops

87. Schrijf een `for`-loop die van 1 tot en met 10 telt en ieder getal afdrukt.
88. Schrijf een `for`-loop die van 10 tot en met 1 telt en ieder getal afdrukt.
89. Schrijf een `for`-loop die alle even getallen van 2 tot en met 20 afdrukt.
90. Schrijf een `for`-loop die de tafel van 7 afdrukt tot en met 70.
91. Schrijf een `for`-loop die de som van alle getallen van 1 tot en met 100 berekent en print het resultaat met `console.log(sum)`.
92. Schrijf een `for`-loop die alle letters van het woord `"hello"` afdrukt.
93. Schrijf een `for`-loop die alle getallen tussen twee door de gebruiker ingevoerde getallen afdrukt.
94. Schrijf een `for`-loop die de grootste waarde in een `number[]` array vindt.
95. Schrijf een `for`-loop die alle elementen van een `string[]` array afdrukt.
96. Schrijf een `for`-loop die alle oneven getallen tussen twee door de gebruiker ingevoerde getallen afdrukt.

## Do While Loops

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

107. Schrijf een programma dat de gebruiker vraagt om zijn/haar naam in te voeren en vervolgens begroet met `"Hallo [naam]!"`. Als de gebruiker `'stop'` invoert, stopt het programma.
108. Schrijf een programma dat de gebruiker vraagt om een getal in te voeren en controleert of het getal groter is dan 10. Als dit het geval is, moet het programma `"Het getal is groter dan 10"` afdrukken, anders moet het programma `"Het getal is kleiner of gelijk aan 10"` afdrukken. Het programma moet blijven vragen om nieuwe getallen totdat de gebruiker `'stop'` invoert.
109. Schrijf een programma dat de gebruiker vraagt om zijn/haar leeftijd in te voeren en controleert of hij/zij oud genoeg is om alcohol te drinken. Als de gebruiker 18 jaar of ouder is, moet het programma `"Je bent oud genoeg om alcohol te drinken"` afdrukken, anders moet het programma `"Je bent te jong om alcohol te drinken"` afdrukken. Het programma moet blijven vragen om nieuwe leeftijden totdat de gebruiker `'stop'` invoert.
110. Schrijf een programma dat de gebruiker vraagt om zijn/haar naam in te voeren en controleert of deze overeenkomt met een vooraf gedefinieerde lijst van namen. Als de naam overeenkomt met een naam in de lijst, moet het programma `"Welkom [naam]!"` afdrukken, anders moet het programma `"Je bent niet welkom hier"` afdrukken. Het programma moet blijven vragen om nieuwe namen totdat de gebruiker `'stop'` invoert.
111. Schrijf een programma dat de gebruiker vraagt om zijn/haar favoriete kleur in te voeren en vervolgens controleert of deze overeenkomt met een vooraf gedefinieerde lijst van kleuren. Als de kleur overeenkomt met een kleur in de lijst, moet het programma `"Mijn favoriete kleur is ook [kleur]"` afdrukken, anders moet het programma `"Ik hou niet van die kleur"` afdrukken. Het programma moet blijven vragen om nieuwe kleuren totdat de gebruiker `'stop'` invoert.
112. Schrijf een programma dat de gebruiker vraagt om 5 getallen in te voeren en deze in een array opslaat. Het programma moet vervolgens de grootste waarde in de array bepalen en afdrukken.
113. Schrijf een programma dat een `string[]` array met 5 namen bevat. Het programma moet de gebruiker vragen om een naam in te voeren en controleren of deze in de array voorkomt (bijv. met `.includes()`). Als de naam in de array voorkomt, moet het programma `"Ja, die naam zit in de lijst!"` afdrukken, anders moet het programma `"Nee, die naam zit niet in de lijst"` afdrukken.
114. Schrijf een programma dat een `number[]` array met 10 getallen bevat. Laat de gebruiker de 10 getallen opgeven. Het programma moet het gemiddelde van de getallen berekenen en afdrukken.
115. Schrijf een programma dat een `number[]` array met 10 getallen bevat. Laat de gebruiker de 10 getallen opgeven. Het programma moet alle getallen in de array afdrukken die deelbaar zijn door 3.
116. Schrijf een programma dat de gebruiker vraagt om een cijfer tussen 1 en 10 in te voeren en vervolgens het cijfer omzet naar een lettercijfer. Bijvoorbeeld, als de gebruiker `8` invoert, moet het programma `"B"` afdrukken. Gebruik hiervoor een `switch`-statement. Als de gebruiker een getal invoert dat buiten de range 1-10 valt, moet het programma een foutmelding afdrukken.
117. Schrijf een programma dat de gebruiker vraagt om een getal in te voeren en vervolgens alle even getallen afdrukt tot het ingevoerde getal. Gebruik hiervoor een loop en een `if`-statement.
118. Schrijf een programma dat de gebruiker vraagt om een wachtwoord in te voeren. Het programma moet blijven vragen om een wachtwoord totdat de gebruiker het juiste wachtwoord invoert. Gebruik hiervoor een loop en een `if`-statement.
119. Schrijf een programma dat de gebruiker vraagt om 5 getallen in te voeren. Het programma moet vervolgens het grootste en het kleinste getal afdrukken. Gebruik hiervoor een loop, een `if`-statement en variabelen om de grootste en kleinste waarde bij te houden.
120. Schrijf een programma dat de gebruiker vraagt om een cijfer tussen 1 en 7 in te voeren en vervolgens de corresponderende dag van de week afdrukt. Gebruik hiervoor een `switch`-statement.
121. Schrijf een programma dat de gebruiker vraagt om een getal tussen 1 en 10 in te voeren en vervolgens de tafel van vermenigvuldiging voor dat getal afdrukt. Gebruik hiervoor een loop en `console.log()` om de berekeningen af te drukken.

## Functies

122. Schrijf een functie genaamd `halloWereld(): void` die `"Hallo, Wereld!"` naar de console print.
123. Schrijf een functie genaamd `groetUser()` die de gebruiker vraagt om zijn/haar naam in te voeren en vervolgens een begroeting met die naam naar de console print.
124. Schrijf een functie genaamd `berekenSom()` die twee getallen van de gebruiker vraagt en de som van deze getallen berekent en naar de console print.
125. Schrijf een functie genaamd `berekenGemiddelde()` die een reeks getallen van de gebruiker vraagt (opgeslagen in een `number[]`) en het gemiddelde van deze getallen berekent en naar de console print.
126. Schrijf een functie genaamd `isEven(): boolean` die een getal van de gebruiker vraagt en controleert of het getal even is. De functie moet `true` teruggeven (`return`) als het getal even is en `false` als het getal oneven is.
127. Schrijf een functie genaamd `faculteit()` die een getal van de gebruiker vraagt en de faculteit van dat getal berekent en naar de console print.
128. Schrijf een functie genaamd `omkeerString()` die een woord van de gebruiker vraagt en de omgekeerde versie van dat woord naar de console print.
129. Schrijf een functie genaamd `isPalindroom(): boolean` die een woord van de gebruiker vraagt en controleert of het woord een palindroom is. De functie moet `true` teruggeven als het woord een palindroom is en `false` als dat niet het geval is.
130. Schrijf een functie genaamd `berekenMacht()` die twee getallen van de gebruiker vraagt, waarbij het eerste getal de basis is en het tweede getal de exponent. De functie moet de waarde van de basis tot de macht exponent berekenen en naar de console printen.
131. Schrijf een functie genaamd `schrijfTafel()` die een getal van de gebruiker vraagt en de vermenigvuldigingstafel van dat getal afdrukt naar de console.

## Basis OOP

132. Maak een class genaamd `Persoon` met getypeerde properties zoals `naam: string`, `leeftijd: number` en `geslacht: string` (via `constructor(...)`). Schrijf vervolgens code om een object (`new Persoon(...)`) van deze class te maken en de properties in de console af te drukken.
133. Breid de `Persoon` class uit met een methode genaamd `groet(): void`, die een begroeting afdrukt met de naam van de persoon (`this.naam`). Maak een object van deze class en roep de `groet()` methode aan.
134. Maak een class genaamd `Rechthoek` met properties zoals `lengte: number` en `breedte: number`. Voeg een methode toe genaamd `berekenOppervlak(): number` die de oppervlakte van de rechthoek berekent en retourneert. Test de methode met verschillende lengtes en breedtes.
135. Creëer een class genaamd `BankRekening` met properties zoals `rekeningnummer: string`, `naam: string` en `saldo: number` (maak `saldo` bijvoorbeeld `private`). Voeg methoden toe voor het storten en opnemen van geld van de rekening. Test de methoden met enkele transacties.
136. Maak een class genaamd `Student` die overerft van de `Persoon` class (`class Student extends Persoon`, gebruik `super(...)` in de constructor). Voeg een extra property toe genaamd `studentnummer: string` en een methode genaamd `toonInfo(): void` die zowel de properties van de `Persoon` class als het `studentnummer` afdrukt.
137. Maak een class genaamd `Auto` met properties zoals `merk: string`, `model: string` en `bouwjaar: number`. Schrijf code om een `Auto[]` array te maken en deze in de console af te drukken.
138. Maak een class genaamd `Rekenmachine` met een statische methode genaamd `optellen` (`static optellen(a: number, b: number): number`) die twee getallen optelt en het resultaat retourneert. Gebruik de methode (`Rekenmachine.optellen(...)`) om de som van twee getallen af te drukken.
139. Maak een class genaamd `Cirkel` met een property genaamd `straal: number` en een methode genaamd `berekenOmtrek(): number` die de omtrek van de cirkel berekent en retourneert (gebruik `Math.PI`). Test de methode met verschillende stralen.
140. Creëer een class genaamd `Product` met properties zoals `naam: string`, `prijs: number` en `beschikbaarheid: boolean`. Voeg een methode toe genaamd `checkBeschikbaarheid(): boolean` die controleert of het product op voorraad is. Test de methode met verschillende producten.
141. Maak een class genaamd `Bank` met een `BankRekening[]` array als property. Voeg methoden toe voor het toevoegen en verwijderen van bankrekeningen aan de lijst, evenals een methode om alle bankrekeningen af te drukken. Test de methoden met enkele bankrekeningen.

## OOP Advanced

142. Maak een class genaamd `Medewerker` met properties zoals `naam: string`, `salaris: number` en een methode genaamd `berekenBonus(): number` die een bonus voor de werknemer berekent op basis van het salaris. Maak vervolgens subklassen zoals `Manager` en `Developer` die de `berekenBonus()` methode overschrijven (`override`) om een specifieke bonusberekening te implementeren.
143. Maak een class genaamd `Voertuig` met properties zoals `merk: string`, `model: string` en een methode genaamd `startMotor(): void` die aangeeft dat het voertuig is gestart. Maak vervolgens subklassen zoals `Auto` en `Motor` die de `startMotor()` methode overschrijven (`override`) om specifieke startgedragingen te implementeren.
144. Maak een class genaamd `Persoon` met properties zoals `naam: string` en `leeftijd: number` en een methode genaamd `introduceer(): void` die de persoon introduceert door naam en leeftijd af te drukken. Maak vervolgens subklassen zoals `Student` en `Leraar` die de `introduceer()` methode overschrijven (`override`) om specifieke introducties voor die rollen te implementeren.
145. Maak een class genaamd `BankRekening` met properties zoals `rekeningNummer: string`, `balans: number` en een methode genaamd `opnemen(bedrag: number): void` die een bedrag van de balans aftrekt. Maak vervolgens subklassen zoals `SpaarRekening` en `BetaalRekening` die de `opnemen()` methode overschrijven (`override`) om specifieke validatie of gedragingen toe te voegen.
146. Maak een class genaamd `GameCharacter` met properties zoals `name: string` en `health: number` en implementeer een methode genaamd `attack(): void` die aangeeft hoe het personage aanvalt. Maak vervolgens subklassen zoals `Warrior` en `Mage` die de `attack()` methode overschrijven (`override`) met hun eigen aanvalsmechanismen.
147. Maak een class genaamd `Game` met properties zoals `title: string` en `genre: string` en implementeer een methode genaamd `playGame(): void` die aangeeft hoe het spel wordt gespeeld. Maak vervolgens subklassen zoals `PuzzleGame` en `ShooterGame` die de `playGame()` methode overschrijven (`override`) met hun eigen speelstijl.

## Challenges

### Probleemoplossen

1. Schrijf een functie `priemZoeker(n: number): number[]` die alle priemgetallen van 1 t/m `n` teruggeeft. *(Een priemgetal is een getal dat enkel deelbaar is door 1 en zichzelf).*
2. Schrijf een functie `keerOm(s: string): string` die de positie van de woorden in de string omkeert. (`"Hallo mijn naam is Niels"` wordt dan: `"Niels is naam mijn Hallo"`).
3. Schrijf een functie `uniekeTekens(s: string): boolean` die aangeeft of een gegeven string enkel unieke tekens bevat (niet één teken mag vaker dan 1x voorkomen). Laat de functie een `boolean` teruggeven die aangeeft of de invoer hieraan voldoet of niet.
4. Schrijf een functie `gemiddeldeVinder(x: number[]): { gemiddelde: number; modus: number }` die van de invoer het gemiddelde en de modus teruggeeft. *(De modus is de waarde die het vaakst voorkomt in de lijst).*
5. Schrijf een functie `fibonacci(x: number): number` die het `x`'de getal in de Fibonacci-reeks weergeeft. *(De Fibonacci-reeks is een reeks getallen waar ieder getal de optelling van zijn twee voorgangers is – de reeks begint met 0 en 1. Begin van de reeks: 0, 1, 1, 2, 3, 5, 8, etc. Laat je functie de waarde berekenen, geef dus niet een hardcoded reeks op).*
6. Schrijf een functie `pascalDriehoek(x: number): void` die een Pascaldriehoek van hoogte `x` op het scherm schrijft. *(Een Pascaldriehoek is een driehoeksweergave van verschillende cijferwaarden. De driehoek begint altijd met een enkele 1 bovenaan. Alle waarden daaronder zijn de optellingen van hun linker en rechter bovenbuur. Zie afbeelding).*
   ![Pascal Triangle](https://github.com/Tormie/CSOpdrachtenBoek/blob/main/PascalTriangle.png)
7. Schrijf een functie `anagram(s: string): string[]` die in de gegeven string `s` kijkt of er woorden in staan die een anagram van elkaar zijn. Laat de functie deze woorden teruggeven. *(Een anagram is een woord dat uit dezelfde letters bestaat als het woord waarmee vergeleken wordt).* Voorbeeld: `"Het bezoeken van deze engte stond hem erg tegen."`
8. Schrijf een functie `rekenWonder(): void` die alle mogelijkheden om `+` en `-` (of niets) tussen een rij van de getallen 1 t/m 9 berekent (en weergeeft) waarbij het resultaat `100` is. *(Voorbeeld: `1+2+3-4+5+6+78+9=100`).*
9. Schrijf een functie `stringFramed(s: string): void` die alle woorden van een string op een losse regel en het totaal omkaderd weergeeft. *(Voorbeeld: `"Hallo wereld in een lijst"`).*
   ![HW framed](https://github.com/Tormie/CSOpdrachtenBoek/blob/main/HW%20framed.png)
10. Schrijf een functie `schrikkelJaar(x: number): number[]` die de `x` eerstvolgende schrikkeljaren weergeeft.
11. Schrijf een functie `losseCijfers(x: number): number[]` die alle cijfers waaruit het getal `x` bestaat als losse waarden in een array teruggeeft. *(Voorbeeld: `losseCijfers(2345)` = `[2, 3, 4, 5]`).*
12. Schrijf een functie `intNaarBinair(x: number): string` die van een geheel getal een string maakt die zijn binaire waarde weergeeft (zonder `.toString(2)` te gebruiken). *(Voorbeeld: `intNaarBinair(5)` = `"101"`).*
13. Schrijf een functie `binairNaarInt(b: string): number` die van een string-weergave van een binair getal de numerieke waarde uitrekent en weergeeft (zonder `parseInt(b, 2)` te gebruiken).

### Games

Voor alle hier te maken games geldt dat deze games in een loop moeten draaien. De game moet de speler om zijn naam vragen en deze gedurende de hele game onthouden. De game moet na ieder potje de speler vragen of hij nog een keer wil spelen. Als dit zo is dan mag de game niet afgesloten worden, maar moet deze een interne oplossing hebben om het proces te herstarten. De spellen moeten voldoende communicatief zijn naar de speler, zodat deze op alle mogelijke momenten doorheeft wat er precies gebeurt.

1. Maak **Steen-Papier-Schaar** waarin je het tegen de computer opneemt.
2. Maak **Boter, Kaas en Eieren** waarin je het tegen de computer of een andere speler opneemt. Zorg voor een visuele weergave van het speelveld.
3. Maak een **dobbelspel** waarin je het aantal te gooien dobbelstenen kunt kiezen. Speel het tegen de computer of een andere speler. Degene met het hoogste totaal aantal ogen wint.
4. Maak **Mastermind**. Mastermind is een spel voor 1 speler waarin deze een getal van 4 cijfers moet raden. Een speler mag 10 keer raden en krijgt iedere keer teruggekoppeld hoeveel cijfers er juist zijn maar op de verkeerde plek staan en hoeveel cijfers er juist zijn en op de juiste plek staan.
5. Maak **BlackJack (21en)**. Zoek de regels voor BlackJack op als je deze niet kent en implementeer deze allemaal. De computer is de deler.
6. Maak **Memory** voor een of meer spelers, zorg voor een duidelijke grafische (ASCII/console) weergave en volg de spelregels.
7. Maak **Lingo**. Zoek of stel zelf een lijst met mogelijke 5-letterwoorden op en laat een speler het woord raden. De eerste beurt krijgt de speler een van de letters van het te raden woord. De speler mag 5x proberen dit woord te raden en krijgt terug of een letter goed is en op de goede plek staat of goed is en op de verkeerde plek staat (eventueel met ANSI-kleuren!).
8. Maak **Zeeslag**. Let op: dit is een erg complexe game. Zorg ervoor dat een speler dit tegen de computer kan spelen. Zorg voor een goede willekeurige plaatsing van de computerschepen en bedenk een goede oplossing voor de speler om schepen te plaatsen. Laat de computer 'slim' maar eerlijk spelen, dus wanneer hij een schip geraakt heeft probeert hij dat schip eerst te vernietigen.

### De Ultieme Uitdaging!

Het uitvoeren van deze opdracht vraagt een goede algemene kennis van het programmeren in TypeScript (of een andere OOP-taal). Zorg ervoor dat je alles goed scheidt en iedere class en interface zijn eigen `.ts`-bestand geeft (met ES Modules `import`/`export`). Het is essentieel dat je met classes werkt en het gebruik van `enum`, `interface` en `abstract class` kan ook handig zijn.

Benodigde kennis: datatypen, expressies, operatoren, beslissingen, strings, loops, functies, arrays, classes, interfaces, enums, file system (`node:fs`).

**De opdracht:**
Maak een game die gebaseerd is op de oorspronkelijke **Rogue (1980)**. In deze game moet er iedere keer dat je speelt een willekeurig level gegenereerd worden. Als speler is je doel alle vijanden in het level te verslaan om vervolgens in een nieuw level geplaatst te worden. Door vijanden te verslaan krijg je XP en eventueel gold en items. Na een x-aantal levels krijg je een store waar je items kunt kopen die je character sterker maken. Zorg dus voor een werkbare character en inventory implementatie.

![Rogue Screenshot](https://github.com/Tormie/CSOpdrachtenBoek/blob/main/Rogue_Screenshot.png)

**Mechanics:**
Als speler beweeg je je door de kamer met de pijltjestoetsen *(tip: in Node.js kun je `process.stdin.setRawMode(true)` en `node:readline` `emitKeypressEvents` gebruiken om direct toetsaanslagen zonder Enter uit te lezen)*. Je beweegt een vakje per keer. Iedere keer als je beweegt, bewegen de vijanden (die je gezien hebben) naar je toe of vallen je aan als dat mogelijk is.
Als je naar een vakje beweegt waar zich een vijand bevindt, dan val je deze vijand aan met het wapen dat je character op dat moment in zijn hand(en) heeft.

**Layout:**
De gegenereerde levels moeten `64` bij `32` karakters zijn, daarnaast moet er wat ruimte zijn voor een rudimentaire GUI die de eigenschappen van je character weergeeft. Zorg ervoor dat de buitenrand van de kamer een duidelijke muur is, en dat het GUI-deel goed te onderscheiden is van de rest.
Gebruik alleen ASCII-tekens voor de visuele weergave (eventueel aangevuld met ANSI-kleuren). Kies duidelijke karakters voor je speler en voor vijanden en pickups.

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
