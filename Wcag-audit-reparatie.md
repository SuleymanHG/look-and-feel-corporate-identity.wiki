## TEST 1 Lighthouse test
Ik heb mijn eigen site gecheckt op toegankelijkheid, hiervoor heb ik eerst een light house test gedaan om te kijken wat de score is.

![Schermafbeelding 2024-12-06 200848](https://github.com/user-attachments/assets/0918c78c-ea1e-42d3-9a8a-b1ea0b6b3c94)

Voor de light house test kreeg mijn site een score van 100, dus voor de audits die de light house test uitvoert waren er geen problemen. Op de foto kan je een streep zien onder "**Additional items to manually check (10)**". Ik ga deze handmatige tests uitvoeren om te zien of de site toegankelijk is voor gebruikers.

## TEST 2 Handmatige tests
Dit is de lijst die was gegeven voor handmatige test na de light house test.

1. Interactive controls are keyboard focusable
1. Interactive elements indicate their purpose and state
1. The page has a logical tab order
1. Visual order on the page follows DOM order
1. User focus is not accidentally trapped in a region
1. The user's focus is directed to new content added to the page
1. HTML5 landmark elements are used to improve navigation
1. Offscreen content is hidden from assistive technology
1. Custom controls have associated labels
1. Custom controls have ARIA roles

### 1e Test keyboard
**Welke punten hier te pas komen:**
1. [Interactive controls are keyboard focusable](https://developer.chrome.com/docs/lighthouse/accessibility/interactive-element-affordance?utm_source=lighthouse&utm_medium=devtools&hl=nl)
1. [Interactive elements indicate their purpose and state](https://developer.chrome.com/docs/lighthouse/accessibility/interactive-element-affordance?utm_source=lighthouse&utm_medium=devtools&hl=nl)
1. [The page has a logical tab order](https://developer.chrome.com/docs/lighthouse/accessibility/logical-tab-order?utm_source=lighthouse&utm_medium=devtools&hl=nl)
1. [Visual order on the page follows DOM order](https://developer.chrome.com/docs/lighthouse/accessibility/visual-order-follows-dom?utm_source=lighthouse&utm_medium=devtools&hl=nl)
1. [The user's focus is directed to new content added to the page](https://developer.chrome.com/docs/lighthouse/accessibility/focus-traps?utm_source=lighthouse&utm_medium=devtools&hl=nl)

Ik heb bekeken wat voor testen ik moest uitvoeren met mijn keyboard. Het kwam erop neer dat ik moest kijken of ik goed kan tabben tussen interactieve elementen in mijn site en ik moest kijken of alles wel logisch verliep tijdens het tabben. 

Ik heb op mijn site een handmatige test uitgevoerd waarbij ik ging tabben door de site heen, snel kwam ik er achter dat ik dit alleen kon doen op mijn navigatie, dus de foto's worden helemaal niet geselecteerd. Verder heb ik gekeken of dit wel een logische volgorde had, dat was er gelukkig wel, het gebruiken van de elementen met spatie/enter werkte ook zonder probleem.

Voor nummer 4 heb ik gekeken of de richting wanner op een logische volgorde gerangschikt is. Dus van links naar recht of van recht naar links. Hiervoor heb ik de site even herladen en begon ik te tabben. Ik zag dat het tabben begon vanaf de linkerkant, dus gewoon volgens de normale lees volgorde.


### 2e Test Screenreader
Ik heb een screen reader test uitgevoerd op mijn site en kwam er achter dat hij helemaal niet toegankelijk is voor mensen die een screen reader gebruiken, de screen reader herkent de tekst niet en leest het ook niet wanneer je aan het tabben bent.

### 3e test interactive elements
Ik heb bij deze test gekeken of mijn interactive elements zoals buttons en links, duidelijk worden weergegeven, zodat er geen verwarring onstaat voor de gebruiker. Ik heb hier gekeken of de gebruikers visuele hints krijgen, waardoor ze beter begrijpen wat het element moet doen. Hier heb ik gelet of er bijvoorbeeld hover is gebruikt. 

Ik heb de knoppen in het navigatie menu bekeken en ze maken allemaal gebruik van hover. de gebruiker kan zo gemakkelijk begrijpen dat er daar een link is naar een andere pagina sinds het feeback geeft wanneer je hoverd over de link.

### 4e test headings and landmarks
Ik heb de headings en landmarks getest van de site met voiceOver zoals aangegeven in het artikel [How To Do an Accessibility Review](https://web.dev/articles/how-to-review).

Mijn site heeft niet veel tekst dus ik had niet veel links om te testen, voiceOver werkte voor de links, verder werkt het niet goed voor de foto's sinds die ingeladen zijn. 
