# Break the Web

Het Web laten 'breken' door features van het platform bewust uit te zetten. Internet snelheid, afbeeldingen, custom fonts, kleur, muis en JavaScript.

Ik ga de website van mijn vorige stage plek **BARTS** testen op de volgende features :

**1. Performance test & Internet snelheid:**

Doe een performance test en onderzoek hoe websites werken als iemand met een hele lage internet snelheid een website bezoekt.

Analyseer de verschillende metrics voor een Performance test met [Lighthouse](https://developer.chrome.com/docs/lighthouse) of [PageSpeed Insights](https://pagespeed.web.dev/). Lees per metric wat het is, wat het meet en hoe je het zou kunnen verbeteren. Bekijk welke Opportunities en Diagnostics zijn gevonden

**2. Javascript (volledig):**

Onderzoek wat er gebeurt als JavaScript uit staat, het niet goed doet of wordt geblokkeerd in verband met veiligheids-instellingen. Doet alles het nog? Werk het menu goed? Kun je formulieren nog wel gebuiken?

**3. Muis/Trackpad**

Onderzoek of je een site nog wel goed kan bedienen als je geen muis of trackpad kan gebruiken.

***

## **1. Performance test & Internet snelheid:**

Ik heb hier een lighthouse test gedaan voor performance desktop en mobile versie.

### Desktop:

![Screenshot 2024-04-17 110924](https://github.com/Abeeryu/break-the-web/assets/144008500/77eea5ae-4a31-4051-b0a2-5d62b82b0308)

### First Contentful Paint (FCP):

is one of six metrics tracked in the Performance section of the Lighthouse report. It marks the time at which the first text or image is painted.

The Lighthouse displays FCP in seconds: 0.8 s

### Total Blocking Time:

Sum of all time periods between FCP and Time to Interactive, when task length exceeded 50ms, expressed in milliseconds.

The Lighthouse report displays TBT in milliseconds: 200 ms

### Speed Index:

Speed Index shows how quickly the contents of a page are visibly populated.

Lighthouse displays Speed Index in seconds: 2.3 s

### Largest Contentful Paint:

It marks the time at which the largest text or image is painted.

Lighthouse displays LCP in seconds: 2.4 s

### Cumulative Layout Shift:

It measures the movement of visible elements within the viewport.

Lighthouse display is: 2.01

Diagnostics:

![Screenshot 2024-04-17 110937](https://github.com/Abeeryu/break-the-web/assets/144008500/954346d6-5b33-4bf7-8164-59a14eca95f6)
![Screenshot 2024-04-17 110950](https://github.com/Abeeryu/break-the-web/assets/144008500/d67999f8-5f9e-417a-8b4d-db7db036b6dc)

### Mobile:

![Screenshot 2024-04-17 105840](https://github.com/Abeeryu/break-the-web/assets/144008500/ca90dd1b-7e6a-4eb4-8496-177ad7f61c46)

### First Contentful Paint (FCP):

The Lighthouse displays FCP in seconds: 2.6 s

### Total Blocking Time:

The Lighthouse report displays TBT in milliseconds: 2,620 ms

### Speed Index:

Lighthouse displays Speed Index in seconds: 32.5 s

### Largest Contentful Paint:

Lighthouse displays LCP in seconds: 10.3 s

### Cumulative Layout Shift:

Lighthouse display is: 1.401

Diagnostics:

![Screenshot 2024-04-17 110620](https://github.com/Abeeryu/break-the-web/assets/144008500/2d38e1b7-6aa6-4424-a89d-c61c7b03bc8b)
![Screenshot 2024-04-17 110635](https://github.com/Abeeryu/break-the-web/assets/144008500/f725c8ba-d18a-4f2d-ae57-140573b380c9)

## **2. Java Script (volledig):**

Ik heb naar Instellingen > Privacy en beveiliging > Site-instellingen > JavaScript gegaan. Hier kan je de Js in en uit schakelen.

### Met en zonder JS:

1. De slider werkt wel met Js, maar zonder Js kunnen de foto's niet laden en de slider werkt niet.

![Screenshot 2024-04-17 113500](https://github.com/Abeeryu/break-the-web/assets/144008500/71832532-a35b-47a0-adeb-95d570f74b33)
![Screenshot 2024-04-17 113431](https://github.com/Abeeryu/break-the-web/assets/144008500/ceeedfb6-9906-4d66-bbf0-1587c27a24fc)

2. De video werkt wel met Js, maar zonder Js werkt niet.

![Screenshot 2024-04-17 112602](https://github.com/Abeeryu/break-the-web/assets/144008500/250037e7-b780-422e-8269-2765916a1ae7)
![Screenshot 2024-04-17 112527](https://github.com/Abeeryu/break-the-web/assets/144008500/861f4989-f531-4ab6-a276-56bc25124be5)

3. De footer verschijnt wel met Js, maar hij verschijnt niet zonder Js.

![Screenshot 2024-04-17 112548](https://github.com/Abeeryu/break-the-web/assets/144008500/c2f3a262-ca2f-4993-a187-f74504ff0ba7)
![Screenshot 2024-04-17 112752](https://github.com/Abeeryu/break-the-web/assets/144008500/78b60f31-0b65-48da-bc72-215d0c12b1aa)


## **3. Muis/Trackpad:**

Ik heb een tab website gedaan. Ik kan overal met de tab komen. Maar het is niet altijd duidelijk waar de muis ligt.

Hier is wel duidelijk waar staat he.

![Screenshot 2024-04-19 004836](https://github.com/Abeeryu/break-the-web/assets/144008500/ad825497-dd60-42b6-b16b-dce6f3505cfc)

In de groot images en video's was het niet echt duidelijk. Ik besteed wat tijd om het te vinden. Misschien kunnen ze een kleur geven aan de de vierkant.

![Screenshot 2024-04-19 004911](https://github.com/Abeeryu/break-the-web/assets/144008500/e7de494a-7966-4003-9f04-6a081dc00e93)
![Screenshot 2024-04-19 004955](https://github.com/Abeeryu/break-the-web/assets/144008500/bdbf4c76-787f-4c89-8f4a-53c9cdae906c)
