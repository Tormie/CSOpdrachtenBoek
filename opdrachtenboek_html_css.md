# Opdrachtenboek HTML & CSS SDG

*So you want to be a web developer*

```html
<section class="welkom-kaart">
    <h2>Welkom bij HTML &amp; CSS!</h2>
    <p>Van je eerste tag tot een volledig responsive website.</p>
</section>
```

```css
.welkom-kaart {
    padding: 1.5rem;
    border-radius: 12px;
    background: linear-gradient(135deg, #2563eb, #1e40af);
    color: #ffffff;
}
```

# Inhoudsopgave
- [Opdrachtenboek HTML \& CSS SDG](#opdrachtenboek-html--css-sdg)
- [Inhoudsopgave](#inhoudsopgave)
- [Vooraf](#vooraf)
- [Cheat Sheet](#cheat-sheet)
- [Opdrachten (Iteratief Project)](#opdrachten-iteratief-project)
  - [1. Basis Structuur \& Elementen](#1-basis-structuur--elementen)
  - [2. Attributen, Links \& Afbeeldingen](#2-attributen-links--afbeeldingen)
  - [3. Semantische HTML \& Lijsten](#3-semantische-html--lijsten)
  - [4. CSS Basis \& Kleuren](#4-css-basis--kleuren)
  - [5. Box Model \& Typografie](#5-box-model--typografie)
  - [6. Selectors: Lijsten, Nth-child \& Combinators](#6-selectors-lijsten-nth-child--combinators)
  - [7. Voor en Na Elementen (::before, ::after, + en ~)](#7-voor-en-na-elementen-before-after--en-)
  - [8. Flexbox Layout](#8-flexbox-layout)
  - [9. Positionering](#9-positionering)
  - [10. Tabellen](#10-tabellen)
  - [11. Formulieren (Forms)](#11-formulieren-forms)
  - [12. Responsive Design \& Afwerking](#12-responsive-design--afwerking)
- [Challenges](#challenges)
    - [CSS Puzzels \& Componenten](#css-puzzels--componenten)
    - [De Ultieme Uitdaging!](#de-ultieme-uitdaging)

# Vooraf

Dit boek is bedoeld als oefenbundel voor leerlingen die de basis van HTML en CSS al hebben gehad. Kies met je docent een thema en werk verder aan je bestaande website. Maak de onderdelen waarnaar een opdracht verwijst eerst aan als je die nog niet hebt.
* Installeer een code-editor zoals VS Code (tip: installeer de extensie **Live Server** zodat je wijzigingen direct in de browser ziet).
* Maak één projectmap aan met daarin een `index.html`, een `style.css` en een map `images/`.
* **Iteratief werken:** Alle opdrachten bouwen voort op **dezelfde** `index.html` en `style.css`. Je gooit geen code weg, maar breidt je website stap voor stap uit tot één compleet eindproject (jouw eigen Developer / Portfolio / Hobby-website).
* Maak een GitHub repository en deel deze met je docent.
* Geef door middel van commentaar aan bij welke opdracht het stukje code hoort:
  * In HTML: `<!-- Opdracht 12 -->`
  * In CSS: `/* Opdracht 28 */`
* Commit aan het eind van je lesdag/uur al je changes zodat ik ze kan nakijken en eventueel feedback geven.
* Zorg ervoor dat je de gehele projectmap gezipt inlevert (of via GitHub, afhankelijk van de instructie).
* Opdrachten met een `*` of `**` zijn extra uitdagend.

# Cheat Sheet

```html
<!DOCTYPE html>
<html lang="nl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Mijn Website</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>
    <header>
        <h1>Welkom</h1>
        <nav>
            <ul>
                <li><a href="#over">Over mij</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </nav>
    </header>
    <main>
        <section id="over">
            <p class="intro">Dit is een paragraaf.</p>
        </section>
    </main>
</body>
</html>
```

```css
/* CSS Variabelen */
:root {
    --hoofdkleur: #2563eb;
    --tekstkleur: #1e293b;
}

/* Selector -> Eigenschap: Waarde; */
body {
    font-family: Arial, sans-serif;
    color: var(--tekstkleur);
    margin: 0;
}

.intro {
    color: var(--hoofdkleur);
}
```

# Opdrachten (Iteratief Project)

Je gaat stap voor stap een complete website bouwen over jezelf, een game, of een onderwerp naar keuze. Werk steeds verder in dezelfde `index.html` en `style.css`.

## 1. Basis Structuur & Elementen

Je oefent met de structuur van een HTML-pagina en een herkenbare koppenhiërarchie.

1. Maak `index.html` aan met `<!DOCTYPE html>`, `<html lang="nl">`, `<head>` en `<body>`. Geef de pagina een `<title>` en zet `<meta charset="UTF-8">` en `<meta name="viewport" content="width=device-width, initial-scale=1.0">` in de `<head>`.
2. Voeg in de `<body>` een hoofdtitel (`<h1>`) toe met de naam van jouw website en daaronder een korte introductie in een `<p>`-element.
3. Maak drie secties aan met tussenkopjes (`<h2>`): bijvoorbeeld `"Over mij"`, `"Vaardigheden"` en `"Projecten"`.
4. Voeg onder een van de tussenkopjes een subkop (`<h3>`) toe en schrijf daaronder een paragraaf met daarin **vetgedrukte** (`<strong>`) en *cursieve* (`<em>`) tekst.
5. Gebruik een `<span>` binnen een paragraaf om één specifiek woord te markeren (zodat we dat later met CSS kunnen stijlen), en voeg ergens een horizontale scheidingslijn (`<hr>`) toe.
6. `*` Gebruik een HTML-commentaar om je `index.html` overzichtelijk op te delen in blokken en voeg een `<meta name="description" content="...">` toe in de `<head>`.

## 2. Attributen, Links & Afbeeldingen

Je oefent met linkdoelen, herbruikbare classes en toegankelijke afbeeldingen.

7. Voeg aan je drie secties (of tussenkopjes) een uniek `id`-attribuut toe (bijvoorbeeld `id="over-mij"`, `id="vaardigheden"`, `id="projecten"`).
8. Geef meerdere `<p>`-elementen een `class`-attribuut (bijvoorbeeld `class="tekst-blok"`).
9. Voeg onder `"Projecten"` een link (`<a>`) toe naar een externe website (zoals GitHub) met de attributen `href`, `target="_blank"` en `rel="noopener noreferrer"`.
10. Voeg een tweede link toe met een `title`-attribuut (tooltip bij hover) die intern naar een van je eigen secties springt via `#id` (bijvoorbeeld `href="#over-mij"`).
11. Plaats in `"Over mij"` een afbeelding (`<img>`) uit je `images/`-map (of een geldige URL). Geef deze verplicht een `src`, een beschrijvend `alt`-attribuut, en een `width`-attribuut.
12. Voeg onder `Projecten` een korte projectbeschrijving toe in een `<p>` en geef die `data-status="afgerond"` of `data-status="in-uitvoering"`. In opdracht 41 gebruik je ditzelfde attribuut voor een badge.

## 3. Semantische HTML & Lijsten

Je oefent met herkenbare paginaonderdelen en met geordende, ongeordende en geneste lijsten.

13. Verpak de bovenkant van je pagina (titel + navigatie) in een `<header>`-element, de hoofdinhoud in een `<main>`-element, en voeg onderaan een `<footer>` toe met een copyright-tekst.
14. Zet elke inhoudelijke sectie (`Over mij`, `Vaardigheden`, `Projecten`) netjes in een eigen `<section>`-element.
15. Maak in de `<header>` een `<nav>`-element met daarin een ongeordende lijst (`<ul>` met `<li>`) van ankerlinks naar alle secties op je pagina.
16. Maak in de sectie `"Vaardigheden"` een ongeordende lijst (`<ul>`) met minstens 6 vaardigheden of hobby's (dit gaan we later uitgebreid stylen met CSS-selectors!).
17. Maak in de sectie `"Projecten"` een geordende lijst (`<ol>`) met minstens 4 projecten of mijlpalen, en nest binnen één van de `<li>`-items een sublijst (`<ul>`) met gebruikte technieken.
18. `**` Wikkel twee van je projecten in een `<article>`-element en voeg bij je afbeelding uit opdracht 11 een `<figure>` en `<figcaption>` toe.

## 4. CSS Basis & Kleuren

Je oefent met een gekoppeld stijlblad, kleurvariabelen en leesbaar contrast.

19. Maak `style.css` aan en koppel deze aan `index.html` met `<link rel="stylesheet" href="style.css">` in de `<head>`.
20. Definieer bovenaan `style.css` in `:root` minstens 4 CSS-variabelen (`--achtergrond`, `--primaire-kleur`, `--accent-kleur`, `--tekst-kleur`).
21. Stel voor `body` de achtergrondkleur en tekstkleur in met jouw CSS-variabelen (`var(...)`), gebruikmakend van een **HEX**-kleur en/of **RGB**-kleur.
22. Geef de `<header>` een achtergrond met een `linear-gradient(...)` en zorg ervoor dat de tekstkleur goed leesbaar blijft (voldoende contrast).
23. Geef de `<span>` uit opdracht 5 een eigen tekstkleur en een semi-transparante achtergrondkleur met `rgba(...)` of `hsla(...)`.
24. `*` Geef alle `<section>`-elementen een eigen achtergrondkleur en voeg een subtiele schaduw (`box-shadow`) toe met `rgba(...)`.
25. `**` Zorg dat wanneer je met de muis over links (`a:hover`) beweegt, de kleur vloeiend verandert met behulp van `transition`.

## 5. Box Model & Typografie

Je oefent met afmetingen, marges, binnenruimte en leesbare tekst.

26. Stel voor `body` een strak lettertype (`font-family`), een `line-height` (bijv. `1.6`) en `margin: 0` in. Voeg ook `* { box-sizing: border-box; }` toe bovenaan je CSS.
27. Geef `<main>` een maximale breedte (`max-width: 1000px`) en centreer deze horizontaal met `margin: 0 auto;`.
28. Geef elke `<section>` ruime `padding`, `margin-bottom`, een `border` en afgeronde hoeken (`border-radius`).
29. Verwijder de standaard opsommingstekens (`list-style: none`) van de navigatielijst in `<header> nav ul` en haal de standaard `padding` en `margin` weg.
30. `*` Geef de `<img>` uit opdracht 11 een `border-radius` (bijvoorbeeld `50%` voor een cirkel), een `border` in jouw accentkleur en `object-fit: cover`.

## 6. Selectors: Lijsten, Nth-child & Combinators

*In dit hoofdstuk ga je specifieke elementen in je lijsten uit hoofdstuk 3 lokaliseren en stylen zonder extra classes in je HTML toe te voegen!*

31. Gebruik een **child combinator** (`>`) om alleen de directe `<li>`-kinderen van je `Vaardigheden`-lijst een eigen achtergrondkleur en padding te geven (zodat eventuele geneste sublijsten niet geraakt worden).
32. Lokaliseer het **eerste** item in je `Vaardigheden`-lijst met `:first-child` en geef het een opvallende `border-left` en vetgedrukte tekst.
33. Lokaliseer het **laatste** item in je `Vaardigheden`-lijst met `:last-child` en geef het een andere achtergrondkleur of afgeronde onderhoeken.
34. Gebruik `:nth-child(even)` en `:nth-child(odd)` op je `Vaardigheden`-lijst (of `Projecten`-lijst) om de even en oneven lijstitems om en om een iets andere tint te geven (zebra-effect).
35. Lokaliseer specifiek het **3e** element in een van je lijsten met `:nth-child(3)` en geef dit item een unieke tekstkleur of schuin lettertype.
36. Gebruik `:nth-child(-n+2)` op de directe `<li>`-kinderen van je `Projecten`-lijst om alleen de eerste twee items een grotere lettergrootte te geven.
37. `*` Gebruik de `:not()` pseudo-class (bijvoorbeeld `li:not(:last-child)`) om alle lijstitems *behalve* de laatste een `margin-bottom` te geven.
38. `**` Gebruik de `:has()` pseudo-class om alleen `<li>`-items die een geneste `<ul>` bevatten (`li:has(ul)`) een speciaal randje of achtergrondkleur te geven.

## 7. Voor en Na Elementen (::before, ::after, + en ~)

*In dit hoofdstuk leer je hoe je met CSS content en stijlen toevoegt **voor** of **na** specifieke elementen, zowel met pseudo-elementen (`::before` / `::after`) als met sibling-combinators (`+` en `~`).*

39. Gebruik `::before` op de `<h2>`-titels van je secties om er automatisch een icoon of symbool voor te plaatsen (bijvoorbeeld `content: "▸ ";` of `"★ ";`) in jouw accentkleur.
40. Gebruik `::after` op externe links (`a[target="_blank"]::after`) om er automatisch `" ↗"` achter te zetten, zodat bezoekers zien dat de link in een nieuw tabblad opent.
41. Gebruik `::after` en `attr(data-status)` op het element uit opdracht 12. Voeg het attribuut eerst toe als je bij dit thema instapt. Toon de status met `content: " [" attr(data-status) "]";` en geef de badge een herkenbare opmaak.
42. Zorg dat in ten minste één sectie een `<p>` direct na de `<h2>` staat. Gebruik `h2 + p` om die intro-alinea een eigen opmaak te geven. Controleer dat een volgende alinea die stijl niet krijgt.
43. Gebruik de **general sibling combinator** (`~`) om alle `<p>`-elementen die *na* een `<h3>` komen (`h3 ~ p`) iets in te laten springen (`padding-left`) of een lichtere tekstkleur te geven.
44. `*` Maak met `::before` op de items in je `Vaardigheden`-lijst een eigen aangepast opsommingsteken (bijv. een gekleurd vierkantje of vinkje `"✓ "`), nadat je `list-style: none` hebt gezet.
45. `**` Voeg een decoratieve lijn toe *onder* (na) elke `<h2>` met `::after` (bijv. `display: block; content: ""; width: 60px; height: 4px; background-color: var(--accent-kleur);`).

## 8. Flexbox Layout

Je oefent met het uitlijnen en verdelen van onderdelen bij verschillende schermbreedtes.

46. Maak van je `<nav> ul` in de `<header>` een **Flexbox** (`display: flex`), zet de links naast elkaar met een nette `gap` en lijn ze uit met `justify-content` en `align-items`.
47. Zorg dat de `<header>` zelf ook een Flexbox is, waarbij de sitenaam (`<h1>`) links staat en de `<nav>` rechts (`justify-content: space-between; align-items: center;`).
48. Geef je bestaande projectenlijst de class `project-kaarten` en geef haar directe `<li>`-items de class `kaart`. Gebruik `display: flex`, `flex-wrap: wrap` en `gap` om dezelfde projecten als kaarten te tonen. Laat de geneste lijst binnen haar eigen project staan.
49. Geef de kaarten een `flex: 1 1 250px;` zodat ze automatisch meeschalen en naar een nieuwe regel springen als het scherm smaller wordt.
50. Maak elke `.kaart` een Flexbox met `flex-direction: column` en `justify-content: space-between`. Geef de kaarten een link, zodat je kunt controleren of links onderaan uitlijnen bij kaarten met verschillende hoeveelheden tekst. Verklein je browservenster en controleer wanneer de kaarten omslaan.
51. `*` Gebruik `align-self` op één specifieke kaart (of navigatie-item) om deze anders uit te lijnen dan de rest, of gebruik `order` in CSS om de visuele volgorde van twee kaarten om te draaien zonder de HTML aan te passen.

## 9. Positionering

Je oefent met elementen die vaststaan, meeschuiven of binnen een container overlappen.

52. Geef je `<header>` `position: sticky; top: 0;` en een `z-index: 100;` zodat de navigatiebalk altijd bovenaan het scherm blijft plakken tijdens het scrollen.
53. Geef een van je `.kaart`-elementen `position: relative;` en plaats daarin een klein label-element (bijv. `<span class="badge">Nieuw</span>`) met `position: absolute; top: 10px; right: 10px;`.
54. Maak onderaan een link terug naar boven, bijvoorbeeld `<a href="#" class="naar-boven" aria-label="Terug naar boven">↑</a>`. Geef de link `position: fixed; bottom: 20px; right: 20px;`, een ronde vorm en een passende `z-index`.
55. `*` Laat een afbeelding of badge in een sectie lichtjes overlappen met de rand van zijn container door gebruik te maken van `position: relative` en negatieve `top`/`left` waarden of `transform: translate(...)`, en controleer de stapelvolgorde met `z-index`.

## 10. Tabellen

Je oefent met tabelkoppen, gegevens en een samenvattende rij.

56. Voeg een nieuwe `<section id="planning">` (of `"Rooster"` / `"Scores"`) toe aan `<main>` en maak daarin een `<table>` met een `<thead>`, `<tbody>` en `<tfoot>`.
57. Vul de tabel met minstens 4 kolommen en 4 rijen aan data (bijvoorbeeld een weekplanning, cijferlijst of projecturen) met `<tr>`, `<th>` en `<td>`.
58. Gebruik in de `<tfoot>` (of een samenvattende rij) het attribuut `colspan` om meerdere cellen samen te voegen (bijvoorbeeld `"Totaal uren"`), en gebruik ergens in je tabel `rowspan` om twee rijen samen te voegen.
59. Stijl de tabel in `style.css` met `border-collapse: collapse; width: 100%;`, nette `padding` op `th` en `td`, en een eigen achtergrondkleur voor de `<thead>`.
60. Gebruik opnieuw `:nth-child(even)` op `tbody tr` om de tabelrijen een zebra-patroon te geven en voeg een `tbody tr:hover` effect toe.

## 11. Formulieren (Forms)

Je oefent met gelabelde velden, toetsenbordfocus en ingebouwde browservalidatie.

61. Voeg onderaan `<main>` een `<section id="contact">` met een `<form>` toe. Maak een statisch formulier en test de ingebouwde browservalidatie met de verzendknop. Voor deze oefening hoef je geen bericht te verzenden of op te slaan.
62. Geef elk invoerveld een `id` en `name` en koppel een `<label>` via `for`. Zet de radioknoppen in een `<fieldset>` met een `<legend>` en geef ze dezelfde `name`. Maak minstens de volgende onderdelen.
    - Een tekstveld voor naam (`type="text"`, `required`, `placeholder`)
    - Een e-mailveld (`type="email"`, `required`, `placeholder`)
    - Een onderwerp-keuzelijst (`<select>` met `<option>`-elementen)
    - Een meerkeuzevraag met `radio`-buttons (bijv. `"Particulier"` / `"Zakelijk"`)
    - Een checkbox (`type="checkbox"`) voor akkoord met de voorwaarden (`required`)
    - Een `<textarea>` voor het bericht
    - Een verzendknop (`<button type="submit">Verstuur</button>`)
63. Gebruik Flexbox op je `<form>` (`display: flex; flex-direction: column; gap: ...`) om alle velden netjes onder elkaar uit te lijnen.
64. Stijl de `input`, `select` en `textarea` met consistente `padding`, `border`, `border-radius` en `font-family: inherit;`.
65. Gebruik de `:focus` pseudo-class op invoervelden om de randkleur (`border-color`) en een subtiele `outline` of `box-shadow` te tonen wanneer iemand in het veld typt.
66. `*` Gebruik `:valid`, `:invalid` en `:not(:placeholder-shown)` om het ingevulde e-mailveld een groene of rode rand te geven. Test het veld met lege invoer, `naam` en `naam@example.com`.

## 12. Responsive Design & Afwerking

Je oefent met een indeling die ook bij weinig schermruimte bruikbaar blijft.

67. Voeg `html { scroll-behavior: smooth; }` toe zodat alle interne ankerlinks en de `"Terug naar boven"`-knop soepel scrollen.
68. Schrijf een `@media (max-width: 768px)` media query waarin je de `<header>` en `<nav> ul` omzet naar `flex-direction: column`, zodat het menu op een telefoon netjes onder elkaar past.
69. Pas de `padding` en lettergroottes aan. Zet een brede tabel in een container met `overflow-x: auto` en controleer dat alleen die container horizontaal kan scrollen. Test op een smal en breed scherm en doorloop de navigatie en het formulier met Tab.
70. `**` Voeg een Dark Mode ondersteuning toe met `@media (prefers-color-scheme: dark)` door binnen `:root` jouw CSS-variabelen te overschrijven met donkere kleuren!

---

# Challenges

### CSS Puzzels & Componenten

1. **CSS-only Dropdown Menu:** Breid je navigatiebalk uit met een submenu (geneste `<ul>`) dat verborgen is (`display: none`) en zichtbaar wordt via `li:hover > ul` en `li:focus-within > ul`. Geef het bovenliggende item een focusbare link of knop en controleer of je de links in het submenu met Tab kunt bereiken.
2. **CSS-only Accordion (FAQ):** Maak een veelgestelde-vragen sectie met `<details>` en `<summary>`, en stijl het pijltje voor de vraag met `::before` en `[open]` zodat het pijltje 90 graden draait als de vraag openklapt.
3. **Timeline met ::before en ::after:** Maak een verticale tijdlijn van jouw opleiding of projecten met een lijst (`<ul>`), waarbij de verticale lijn en de bolletjes volledig met `::before` en `::after` worden getekend.
4. **Tooltip zonder JavaScript:** Maak een element met `data-tooltip="Extra uitleg!"` en toon deze tekst bij `:hover` en `:focus-visible` op een focusbare bediening, met `position: absolute` en `::after`. Gebruik de tooltip voor aanvullende uitleg en zet informatie die iedereen nodig heeft ook als zichtbare tekst op de pagina.
5. **Schaakbord met :nth-child:** Maak een 8x8 grid (met `display: grid` of Flexbox) van 64 `<div>`-vakjes en kleur ze om en om zwart en wit puur met `:nth-child(...)`-formules.

### De Ultieme Uitdaging!

Het uitvoeren van deze opdracht vraagt een goede beheersing van HTML5 en moderne CSS3. Maak voor deze uitdaging een nieuwe map aan met een aparte `ultimate.html` en `ultimate.css` (of bouw een extra pagina die je linkt vanuit je hoofdproject).

**De opdracht:**
Bouw een volledig responsive **Retro Game / Dashboard Portal** (bijvoorbeeld geïnspireerd op een RPG-karakteroverzicht of Rogue-interface uit de programmeerboeken) zonder JavaScript. Werk het portaal uit als een statisch prototype met voorbeeldgegevens. Laat met het karakterformulier de ingebouwde browservalidatie zien.

**Vereisten:**
* **Semantische layout:** `<header>`, `<nav>`, `<main>`, `<aside>` (zijbalk met karakterstats), `<section>` en `<footer>`.
* **Layout:** Gebruik **Flexbox** (en optioneel **CSS Grid**) voor een dashboard-indeling met een vaste/sticky zijbalk en een hoofdgedeelte met kaarten.
* **Kleuren & Thema:** Werk volledig met `:root` CSS-variabelen voor een retro-thema (bijv. donkere achtergrond met neon-groene of gouden accenten).
* **Lijsten & Selectors:** Een *Inventory*-lijst en *Quest-log* waarbij specifieke items (zoals zeldzame items, voltooide quests of eerste/laatste items) automatisch anders worden opgemaakt met `:nth-child()`, `:first-child`, `:last-child`, `+`, `~` en `:not()`.
* **Pseudo-elementen:** Gebruik `::before` en `::after` voor status-badges (`data-rarity="legendary"`), health-bars of iconen voor menu-items.
* **Positionering:** Een sticky navigatiebalk, zwevende notificatie-badges (`position: absolute`) op kaarten, en een vaste mini-statusbalk of "Terug naar boven"-knop (`position: fixed`).
* **Tabel:** Een overzichtstabel met karakterstatistieken of highscores (inclusief `thead`, `tbody`, `tfoot`, `colspan`, zebra-striping en hover-effect).
* **Formulier:** Een "Maak je eigen karakter"-formulier (naam, ras via `<select>`, klasse via `radio`-buttons, start-items via `checkbox`, achtergrondverhaal via `<textarea>`) met `:focus`, `:valid` en `:invalid` styling.
* **Responsive:** Volledig bruikbaar op zowel desktop als mobiel via `@media`-queries.
