## Werkwijze
Ik heb de website laten testen door medestudenten. Daarnaast is de website tijdens een sprintreview getest door de opdrachtgever. Ik heb hierbij gevraagd te testen met de 3 verschillende schermgroottes: Mobile, Tablet en Desktop. Zelf heb ik de website ook zorgvuldig getest op fouten. Hierbij heb ik vooral opgelet of alle tekst juist wordt weergegeven en er dus nergens tekst buiten beeld valt.

***

# Accessibility
Het is de bedoeling dat de toegankelijkheid van de tool een minimale rating van AA heeft volgens de WCAG richtlijnen.

## Lighthouse
Ik heb gebruik gemaakt van de Lighthouse tool in de developer tools van Chrome. Hier heeft de tool een 100% score gehaald op de standaard voorwaarden (Denk aan aria-labels, alt tekst bij afbeeldingen en contrast). 

Verder heb ik nog een aantal handmatige tests gedaan waar ik volgens Lighthouse naar zou moeten kijken.

* Tab volgorde : Ik kan door de tool heen navigeren met tab, spatie/enter.
* HTML5 Landmarks : Ik maak gebruik van `<main>`, `<nav>`, `<article>` en `<section>` voor verbeterde keyboard navigatie op toegankelijkheidstools. 
