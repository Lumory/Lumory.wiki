## Research

### Method/Pattern:
[Choose fitting technology](https://ictresearchmethods.nl/Choose_fitting_technology)

### Onderzoek:

#### Available product analysis
We hebben in deze situatie de opties tussen twee mogelijkheden.

Deze mogelijkheden zijn:
1. v-if
2. v-show

Dit zijn twee mogelijkheden van conditional rendering. Met het doel om child elementen te laten zien 
wanneer een conditie voldoet.

Dus laten we naar beide individuele opties kijken.

**V-if**  
Volgens de documentatie van Vue. Is dat v-if een blok in rendered wanneer de v-if aan een expressie voldoet
Dit zou betekenen dat een blok aan elementen, of in ieder geval de child componenten van de dit element.  
Het is belangrijk om te notuleren dat er enkele properties passen bij v-if, dit zijn v-else en v-else-if. 
Kort uitgelegd wat deze properties zijn. v-else kan gebruikt worden wanneer de expressie van v-if niet voldoet.
v-else-if kan aangesproken worden wanneer er meer dan 2 opties zijn. Hierbij is de eerste via v-if gegaan 
en kan de tweede via v-else-if gaan. Voor meer informatie zoek op over de if statement en elif statements 
in andere talen.

**V-show**  
V-show maakt het blok aan het laat het zitten in de DOM totdat de expressie voldoet. 
Handig om toe te voegen is dat v-else niet werkt op v-show ook kan je v-show niet op de template element 
zetten. v-show toggled eigenlijk alleen de css property van display.

**Verschil**  
Ik wil even kijken naar het verschil aangezien beide opties erg op elkaar lijken maar toch groter verschillen
hebben. Het allergrootste en opvallendste verschil tussen v-if en v-show is dat v-show wel gerendered wordt 
maar de display property aangepast word wanneer de expressie voldoet. Terwijl v-if pas gerendered wordt 
wanneer de expressie voldoet. 

De beste manier om het verschil te beschrijven is dat v-if conditioneel rendered en dat v-show conditioneel
displayed.

#### Criteria
Wat zijn mijn criteria?

1. Ik wil dat de optie die ik kies de snelste is bij het opstarten van de website.
2. Ik wil dat de optie die ik kies niet langzamer is dan 0.5s dan de ander. Als een optie voldoet aan 1 
maar niet aan 2 dan word de beste bij optie 2 gekozen.

#### Prototypes
Ik heb gekozen om gebruik te maken van de devtools om naar opstart snelheid te kijken. Aangezien een 
image hier neerzetten lastig wordt zal ik de statistieken neerzetten.  
Doormiddel van firefox prestaties krijgen we gigantisch veel statistieken.

Voor het gebruik van v-if geeft dit bij de eerste instantie 18.8 ms aan.  
Bij de tweede instantie geeft het 124 ms aan.

Na enkele aanpassingen voor v-show komen we op twee andere antwoorden  
Bij de eerste instantie geeft het 99.8 ms.  
En bij de tweede instantie geeft het 74.3 ms.  

Dit resulteert in   
v-if : 142.8 ms  
v-show : 174.1 ms

Zoals hierboven te zien is, is er van criteria 2 geen spraken omdat het verschil tussen de twee niet
groter is dan 0.5s of 500ms

Het is nog even interessant om te kijken hoelang het laden van de hele pagina duurt bij beide opties.
Het is belangrijk om te noteren dat dit is op een dev server dus de tijden zullen niet zo snel zijn.

v-if : 2.74 seconde
v-show : 3.38 seconde

Ik vind dit bijzondere statistieken dus Ik ga deze test voor beide opties 5 keer doen en deze notuleren.

v-if:
1. 4.05 seconde
2. 3.60 seconde
3. 2.92 seconde
4. 4.08 seconde
5. 3.40 seconde

v-show: 
1. 3.38 seconde
2. 3.35 seconde
3. 3.81 seconde
4. 4.06 seconde
5. 3.35 seconde

*Voor deze tests is gebruik gemaakt van het netwerk tab in de developer tools van firefox.  
*Voor de eerdere test is gebruik gemaakt van het prestatie tab in de developer tools van firefox.

#### Most suitable
Aan de hand van de eerste test zou v-if de beste optie zijn. 
Aan de hand van de tweede test zou v-show de beste zijn. 

Nu tijdens het testen heb ik meer vertrouwen in de tweede test dan in de eerste test. Vanwege mijn 
eigen expertise in het doen van deze testen. 

Hierdoor heb ik gekozne om v-show te gebruiken. Ook kan dit beter zijn voor het meermaal gebruiken. 
Aangezien mijn usecase de functie meermaal gebruikt word. Dus in plaats van meerdere malen hetzelfde 
renderen alleen laten zien.

### Bronnen:
- https://vuejs.org/guide/essentials/conditional.html 
- https://learnvue.co/tutorials/v-if-vs-v-show 