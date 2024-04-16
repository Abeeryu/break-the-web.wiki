# Break the Web

Het Web laten 'breken' door features van het platform bewust uit te zetten. Internet snelheid, afbeeldingen, custom fonts, kleur, muis en JavaScript.

Ik ga de website van mijn vorige stage plek **BARTS** testen op de volgende punten:

1. Performance test & Internet snelheid:

Doe een performance test en onderzoek hoe websites werken als iemand met een hele lage internet snelheid een website bezoekt.

Analyseer de verschillende metrics voor een Performance test met [Lighthouse](https://developer.chrome.com/docs/lighthouse) of [PageSpeed Insights](https://pagespeed.web.dev/). Lees per metric wat het is, wat het meet en hoe je het zou kunnen verbeteren. Bekijk welke Opportunities en Diagnostics zijn gevonden

2. Kleur & kleurenblindheid:

Onderzoek of een website het nog goed doet als er geen kleur kan worden getoond, of als een gebruiker kleurenblind is.

3. Muis/Trackpad:

Onderzoek of je een site nog wel goed kan bedienen als je geen muis of trackpad kan gebruiken.

***

## **1. Performance test & Internet snelheid:**

### Desktop:

![Screenshot 2024-04-17 003401](https://github.com/Abeeryu/break-the-web/assets/144008500/fc3e8e1a-5239-41c2-a538-ada8fc2db251)

### First Contentful Paint (FCP):

is one of six metrics tracked in the Performance section of the Lighthouse report. It marks the time at which the first text or image is painted.

The Lighthouse displays FCP in seconds: 0.6 s

### Total Blocking Time:

Sum of all time periods between FCP and Time to Interactive, when task length exceeded 50ms, expressed in milliseconds.

The Lighthouse report displays TBT in milliseconds: 450 ms

### Speed Index:

Speed Index shows how quickly the contents of a page are visibly populated.

Lighthouse displays Speed Index in seconds: 2.2 s

### Largest Contentful Paint:

It marks the time at which the largest text or image is painted.

Lighthouse displays LCP in seconds: 2.8 s

### Cumulative Layout Shift:

It measures the movement of visible elements within the viewport.

Lighthouse display is: 2.01

![Screenshot 2024-04-17 003510](https://github.com/Abeeryu/break-the-web/assets/144008500/1237ceca-529b-40d2-aace-2b2c7725898b)
![Screenshot 2024-04-17 003528](https://github.com/Abeeryu/break-the-web/assets/144008500/7133ffcf-8757-45fc-81b2-0d3e2d88430d)

### Mobile:

![Screenshot 2024-04-17 003841](https://github.com/Abeeryu/break-the-web/assets/144008500/fd2934ac-a218-4767-a6d1-1a1b74e14b92)

### First Contentful Paint (FCP):

The Lighthouse displays FCP in seconds: 4.0 s

### Total Blocking Time:

The Lighthouse report displays TBT in milliseconds: 3,670 ms

### Speed Index:

Lighthouse displays Speed Index in seconds: 9.4 s

### Largest Contentful Paint:

Lighthouse displays LCP in seconds: 10.5 s

### Cumulative Layout Shift:

Lighthouse display is: 1.053

Diagnostics:

![Screenshot 2024-04-17 003913](https://github.com/Abeeryu/break-the-web/assets/144008500/ffe8de84-122c-4c91-85ca-eb3eca7b7ba8)
![Screenshot 2024-04-17 003934](https://github.com/Abeeryu/break-the-web/assets/144008500/ca3678ee-f135-433f-b6a7-e09bb43966ef)

## **2. Kleur & kleurenblindheid:**

## **3. Muis/Trackpad**