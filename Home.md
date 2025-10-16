# WCAG-audit:

***

(bij het bekijken van andere mensen hun wiki zag ik dat WebTins heel goed gebruik maakte van de markdown langues  en dat heb ik geprobeerd na te doen. het is dus geen copie maar ik wilde ook graag leren hoe je hier goed gebruik van maakt)

## Lighthouse accessibility score

***

<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/c3209e81-335c-44eb-9e93-bc8e688992e0" />

### $\color{#ff0400}{FAILED}$
***

Names and labels 
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/e4e46f55-d917-4d57-aeb9-92e4a7163b82" />
contrast
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/391c6ba0-dfa1-4e0d-974d-e6ebdd71cbb6" />

Manually check:
<img width="100%" height="100%" alt="image" src="https://github.com/user-attachments/assets/d2235835-5cfe-413b-9d0f-2c9bafc58fe8" />

### $\color{#00ff00}{Passed}$
***

* `[aria - *]` attributes komen overeen met hun rollen
>Each ARIA role supports a specific subset of `[aria - *]` attributes. Mismatching these invalidates the aria-* attributes. 

* `[aria-hidden="true"]` komt niet voor in het document `[body]`
>Assistive technologies, like screen readers, work inconsistently when `aria-hidden="true"` is set on the document `<body>`.

* `[aria-*]` attributes have valid values
>Assistive technologies, like screen readers, can't interpret ARIA attributes with invalid values.

* `[aria-*]` attributes are valid and not misspelled
>Assistive technologies, like screen readers, can't interpret ARIA attributes with invalid names.

* Image elements have `[alt]` attributes
>Informative elements should aim for short, descriptive alternate text. Decorative elements can be ignored with an empty alt attribute. 

* `[user-scalable="no"]` is not used in the `<meta name="viewport">` element and the `[maximum-scale]` attribute is not less than 5.
>Disabling zooming is problematic for users with low vision who rely on screen magnification to properly see the contents of a web page.

* ARIA attributes are used as specified for the element's role
>Some ARIA attributes are only allowed on an element under certain conditions. 

* `[aria-hidden="true"]` elements do not contain focusable descendents
>Focusable descendents within an `[aria-hidden="true"]` element prevent those interactive elements from being available to users of assistive technologies like screen readers.

* Elements use only permitted ARIA attributes
>Using ARIA attributes in roles where they are prohibited can mean that important information is not communicated to users of assistive technologies. 

* Background and foreground colors have a sufficient contrast ratio
>Low-contrast text is difficult or impossible for many users to read.

* Document has a `<title>` element
>The title gives screen reader users an overview of the page, and search engine users rely on it heavily to determine if a page is relevant to their search.

* `<html>` element has a `[lang]` attribute
>If a page doesn't specify a `[lang]` attribute, a screen reader assumes that the page is in the default language that the user chose when setting up the screen reader. If the page isn't actually in the default language, then the screen reader might not announce the page's text correctly.

* `<html>` element has a valid value for its `[lang]` attribute
>Specifying a valid `[BCP 47 language]`(https://www.w3.org/International/questions/qa-choosing-language-tags#question) helps screen readers announce text properly.

* Form elements have associated labels
>Labels ensure that form controls are announced properly by assistive technologies, like screen readers.

* Lists contain only `<li>` elements and script supporting elements (`<script> and <template>`).
>Screen readers have a specific way of announcing lists. Ensuring proper list structure aids screen reader output.

* List items `<li>` are contained within `<ul>`, `<ol>` or <menu> parent elements
>Screen readers require list items `<li>` to be contained within a parent `<ul>`, `<ol>` or `<menu>` to be announced properly.

* Touch targets have sufficient size and spacing.
>Touch targets with sufficient size and spacing help users who may have difficulty targeting small controls to activate the targets.

* Cells in a `<table>` element that use the `[headers]` attribute refer to table cells within the same table.
>Screen readers have features to make navigating tables easier. Ensuring `<td>` cells using the `[headers]` attribute only refer to other cells in the same table may improve the experience for screen reader users.

* Heading elements appear in a sequentially-descending order
>Properly ordered headings that do not skip levels convey the semantic structure of the page, making it easier to navigate and understand when using assistive technologies.

* Image elements do not have [alt] attributes that are redundant text.
>Informative elements should aim for short, descriptive alternative text. Alternative text that is exactly the same as the text adjacent to the link or image is potentially confusing for screen reader users, because the text will be read twice.

* Tables have different content in the summary attribute and `<caption>`.
>The summary attribute should describe the table structure, while `<caption>` should have the onscreen title. Accurate table mark-up helps users of screen readers.

## Handmatige test
***

## Keyboard navigatie
***

## Screenreader test
***
