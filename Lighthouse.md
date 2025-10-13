# Testresults:
<img width="687" height="866" alt="Screenshot 2025-10-13 115000" src="https://github.com/user-attachments/assets/ce1a0b11-52cf-447a-8d52-036f921cd1b2" />

## ContrastContrast
_**Links rely on color to be distinguishable.**_
-> Low-contrast text is difficult or impossible for many users to read. Link text that is discernible improves the experience for users with low vision. [Learn how to make links distinguishable](https://dequeuniversity.com/rules/axe/4.10/link-in-text-block).
FAIL

## Names and labels
_**Links do not have a discernible name**_
-> Link text (and alternate text for images, when used as links) that is discernible, unique, and focusable improves the navigation experience for screen reader users. [Learn how to make links accessible](https://dequeuniversity.com/rules/axe/4.10/link-name).
FAIL

<img width="671" height="635" alt="image" src="https://github.com/user-attachments/assets/d6e9914b-595d-49ff-9e7e-da99b82185b4" />

## Interactive controls are keyboard focusable
PASS --> tabben volgt de DOM en alle clickable items zijn keyboard focusable

## Interactive elements indicate their purpose and state
PASS --> linkjes zijn blauw
PASS --> als je over de link hovert word de muis anders

## The page has a logical tab order
PASS --> als je tab gebruikt dan volgt hij de logische leesvolgorde van de tekst 


**Visual order on the page follows DOM order**
PASS --> de DOM loopt in de volgorde hoe je de elementen ziet 

## User focus is not accidentally trapped in a region
PASS --> je kan overall doorheen tabben heen en weer zonder vast te komen zitten

## The user's focus is directed to new content added to the page
PASS --> 

## HTML5 landmark elements are used to improve navigation
FAIL --> voor een aside element word gewoon een div gebruikt er is bijvoorbeeld ook geen main

## Offscreen content is hidden from assistive technology
 
## Custom controls have associated labels
PASS --> alles is tab focusable 

## Custom controls have ARIA roles
-geen elementen hebben een aria role nodig