# WCAG-audit:

***
In de WCAG-audit ga ik de website van de Slapping Studs IJshockeyvereniging bekijken. Dit is om te onderzoeken hoe toegankelijk de website is, want "het web is voor iedereen". Het is daarom belangrijk dat de website voor iedereen een goede gebruikservaring biedt, ook als je bijvoorbeeld een screenreader gebruikt of geen muis hebt.

(Bij het bekijken van de wiki's van andere mensen zag ik dat WebTins heel goed gebruikmaakte van de Markdown-syntax, en dat heb ik geprobeerd na te doen. Het is dus geen kopie, maar ik wilde ook graag leren hoe je hier goed gebruik van maakt. Ik heb daarnaast dit gelezen om te begrijpen hoe ik kleur kan toevoegen aan Markdown: https://github.com/orgs/community/discussions/31570#discussioncomment-3571340)

## Lighthouse accessibility score

***

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/c3209e81-335c-44eb-9e93-bc8e688992e0" />

### $\color{#ff0400}{FAILED}$
***

$\color{#ff0400}{*}$ $\color{#ff0400}{Names}$ $\color{#ff0400}{and}$ $\color{#ff0400}{labels }$
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/e4e46f55-d917-4d57-aeb9-92e4a7163b82" />
* De buttons hebben geen label dat door de screenreader kan worden voorgelezen, waardoor ze niet toegankelijk zijn. 
> Om dit te verhelpen kun je een `aria-label` toevoegen.
* Links hebben geen herkenbare naam, waardoor het voor bijvoorbeeld screenreaders niet duidelijk is dat dit een bezoekbare link is.
> Ook om dit te verhelpen kun je een `aria-label` toevoegen aan de link. <br>
$\color{#ff0400}{*}$ $\color{#ff0400}{Contrast}$
* De links zijn duidelijk blauw, maar niet onderlijnd. Als je geen kleur ziet of er is weinig contrast, is het niet duidelijk dat het een link is.
> Om dit te verhelpen moet je ervoor zorgen dat links die in een stuk tekst voorkomen altijd een contrastverschil van minimaal 3:1 hebben.
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/391c6ba0-dfa1-4e0d-974d-e6ebdd71cbb6" />

### $\color{#00ff00}{Passed}$
*** 

* $\color{#00ff00}{[aria-*]}$ attributes match their roles
>Each ARIA role supports a specific subset of $\color{#42f581}{[aria - *]}$ attributes. Mismatching these invalidates the $\color{#42f581}{[aria - *]}$ attributes. 
<br>

* $\color{#00ff00}{[aria-hidden="true"]}$ is not present on the document $\color{#00ff00}{<body>}$
>Assistive technologies, like screen readers, work inconsistently when $\color{#42f581}{aria-hidden="true"}$ is set on the document $\color{#42f581}{[body]}$. 
<br>

* $\color{#00ff00}{[aria-*]}$ attributes have valid values
>Assistive technologies, like screen readers, can't interpret ARIA attributes with invalid values.
<br>

* $\color{#00ff00}{[aria-*]}$ attributes are valid and not misspelled
>Assistive technologies, like screen readers, can't interpret ARIA attributes with invalid names.
<br>

* Image elements have $\color{#00ff00}{[alt]}$ attributes
>Informative elements should aim for short, descriptive alternate text. Decorative elements can be ignored with an empty alt attribute. 
<br>

* $\color{#00ff00}{[user-scalable="no"]}$ is not used in the $\color{#00ff00}{<meta name="viewport">}$ element and the $\color{#00ff00}{[maximum-scale]}$ attribute is not less than 5.
>Disabling zooming is problematic for users with low vision who rely on screen magnification to properly see the contents of a web page.
<br>

* ARIA attributes are used as specified for the element's role
>Some ARIA attributes are only allowed on an element under certain conditions. 
<br>

* $\color{#00ff00}{[aria-hidden="true"]}$ elements do not contain focusable descendents
>Focusable descendents within an $\color{#42f581}{[aria-hidden="true"]}$ element prevent those interactive elements from being available to users of assistive technologies like screen readers.
<br>

* Elements use only permitted ARIA attributes
>Using ARIA attributes in roles where they are prohibited can mean that important information is not communicated to users of assistive technologies. 
<br>

* Background and foreground colors have a sufficient contrast ratio
>Low-contrast text is difficult or impossible for many users to read.
<br>

* Document has a $\color{#00ff00}{<title>}$ element
>The title gives screen reader users an overview of the page, and search engine users rely on it heavily to determine if a page is relevant to their search.
<br>

* $\color{#00ff00}{html}$ element has a $\color{#00ff00}{[lang]}$ attribute
>If a page doesn't specify a $\color{#42f581}{[lang]}$ attribute, a screen reader assumes that the page is in the default language that the user chose when setting up the screen reader. If the page isn't actually in the default language, then the screen reader might not announce the page's text correctly.
<br>

* $\color{#00ff00}{html}$ element has a valid value for its $\color{#00ff00}{[lang]}$ attribute
>Specifying a valid $\color{#42f581}{[BCP 47 language]}$ (https://www.w3.org/International/questions/qa-choosing-language-tags#question) helps screen readers announce text properly.
<br>

* Form elements have associated labels
>Labels ensure that form controls are announced properly by assistive technologies, like screen readers.
<br>

* Lists contain only $\color{#00ff00}{li}$ elements and script supporting elements (`<script> and <template>`).
>Screen readers have a specific way of announcing lists. Ensuring proper list structure aids screen reader output.
<br>

* List items are contained within $\color{#00ff00}{ul}$ , $\color{#00ff00}{ol}$ or $\color{#00ff00}{menu}$ parent elements
>Screen readers require list items $\color{#42f581}{li}$ to be contained within a parent $\color{#42f581}{ul}$, $\color{#42f581}{ol}$ or $\color{#42f581}{menu}$ to be announced properly.
<br>

* Touch targets have sufficient size and spacing.
>Touch targets with sufficient size and spacing help users who may have difficulty targeting small controls to activate the targets.
<br>

* Cells in a $\color{#00ff00}{table}$ element that use the $\color{#00ff00}{[headers]}$ attribute refer to table cells within the same table.
>Screen readers have features to make navigating tables easier. Ensuring $\color{#42f581}{td}$  cells using the $\color{#42f581}{[headers]}$ attribute only refer to other cells in the same table may improve the experience for screen reader users.
<br>

* Heading elements appear in a sequentially-descending order
>Properly ordered headings that do not skip levels convey the semantic structure of the page, making it easier to navigate and understand when using assistive technologies.
<br>

* Image elements do not have $\color{#00ff00}{[alt]}$ attributes that are redundant text.
>Informative elements should aim for short, descriptive alternative text. Alternative text that is exactly the same as the text adjacent to the link or image is potentially confusing for screen reader users, because the text will be read twice.
<br>

* Tables have different content in the summary attribute and $\color{#00ff00}{caption}$.
>The summary attribute should describe the table structure, while $\color{#42f581}{caption}$ should have the onscreen title. Accurate table mark-up helps users of screen readers.
<br>

## Handmatige test
***
Hieronder zie je een overzicht van de verschillende onderdelen die Lighthouse adviseert om nog zelf met de hand te testen.
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/d2235835-5cfe-413b-9d0f-2c9bafc58fe8" />

## Keyboard navigatie
***
* Interactive controls are keyboard focusable
>  $\color{#00ff00}{PASS}$ - _Custom interactive controls are keyboard focusable and display a focus indicator._ Alle items waarop je kunt klikken, worden duidelijk gehighlight wanneer je door de website heen tabt.
<br>

* Interactive elements indicate their purpose and state
> $\color{#ff0400}{FAIL}$ - _Interactive elements, such as links and buttons, should indicate their state and be distinguishable from non-interactive elements._ De links zijn duidelijk blauw, maar niet onderlijnd. Als je geen kleur ziet of er is weinig contrast, is het niet duidelijk dat het een link is. Wanneer je eroverheen hovert, verandert de cursor om aan te geven dat ze klikbaar zijn, wat wel goed is. Als de link al bezocht is, verandert de weergave niet visueel, maar voor een screenreader wordt wel aangegeven dat de link bezocht is.
<br>

* The page has a logical tab order
> $\color{#00ff00}{PASS}$ - _Tabbing through the page follows the visual layout. Users cannot focus elements that are offscreen._ Als je door de website heen tabt, volgt de navigatie een logische volgorde.
<br>

* Visual order on the page follows DOM order
> $\color{#00ff00}{PASS}$ - _DOM order matches the visual order, improving navigation for assistive technology._ Ja !
<br>

* User focus is not accidentally trapped in a region
> $\color{#00ff00}{PASS}$ - _A user can tab into and out of any control or region without accidentally trapping their focus._ Nee, dit gebeurt niet!
<br>

* The user's focus is directed to new content added to the page
> $\color{#00ff00}{PASS}$ - _If new content, such as a dialog, is added to the page, the user's focus is directed to it._ Als je naar een nieuwe pagina gaat, wordt de focus naar de nieuwe content gestuurd en niet opnieuw naar de nav, bijvoorbeeld. Er waren geen pop-ups op de site om dit goed te testen.
<br>


## Screenreader test
***
* Offscreen content is hidden from assistive technology
> $\color{#00ff00}{PASS}$ - _Offscreen content is hidden with display: none or aria-hidden=true._ In de navigatiebalk zijn sommige items uitklapbaar en verborgen met display: none. Verder heb ik geen offscreen content gevonden die niet correct is verborgen met aria-hidden="true".
<br> 

* Overig
> $\color{#ff0400}{FAIL}$ - De afbeeldingen op de pagina hadden slechte alt-teksten, zoals "graphic image" of "random picture". Dit zou moeten worden verbeterd door een echte beschrijving toe te voegen van wat er zichtbaar is, zodat ook mensen die een screenreader gebruiken weten wat er op de afbeelding te zien is.

## Interactive Elements
***
Er zijn geen op maat gemaakte interactieve elementen zoals sliders, dropdowns of toggle switches die geen standaard HTML-elementen zijn. Daarom heb ik deze onderdelen niet kunnen controleren.

* Custom controls have associated labels
>_Custom interactive controls have associated labels, provided by aria-label or aria-labelled by._ 
<br>

* Custom controls have ARIA roles
>_Custom interactive controls have appropriate ARIA roles._ 
<br>

## Headings and Landmarks
***
* HTML5 landmark elements are used to improve navigation
> $\color{#ff0400}{FAIL}$ - _Landmark elements `<main>`, `<nav>`, etc. are used to improve the keyboard navigation of the page for assistive technology._ Er wordt slecht gebruikgemaakt van landmarks; er worden veel `<div>`-elementen gebruikt.
<br>

