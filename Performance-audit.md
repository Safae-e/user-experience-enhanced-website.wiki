Website: https://looscacao.com/

# Lighthouse test
## Mobile

![image](https://github.com/user-attachments/assets/6e9dc2a3-06d9-40c5-b9a1-97ccd55d0d26)

### __Problemen:__

**1. _Eliminate render-blocking resources_:** Resources are blocking the first paint of your page. Consider delivering critical JS/CSS inline and deferring all non-critical JS/styles.
   >Bronnen blokkeren de eerste weergave van je pagina. Overweeg om kritieke JS en CSS (nodig voor de bovenkant van je pagina) inline (direct in de HTML) te leveren en alle niet-kritieke 
   JS/CSS (dingen die pas nodig zijn nadat de pagina is geladen of verder naar beneden gescrold wordt) uit te stellen.

**2. _Largest Contentful Paint element:_** This is the largest contentful element painted within the viewport.

> Largest Contentful Paint meet hoe lang het duurt voordat het grootste en belangrijkste inhoudselement (zoals een afbeelding of koptekst) volledig zichtbaar is op het scherm van de gebruiker.

 _**3. Minimize main-thread work:**_ Consider reducing the time spent parsing, compiling and executing JS. You may find delivering smaller JS payloads helps with this.
> Overweeg om de tijd te verminderen die wordt besteed aan het parsen, compileren en uitvoeren van JavaScript. Het leveren van kleinere JavaScript-bestanden kan hierbij helpen.

**_4. Reduce JavaScript execution time_**
> Hoe langer de browser bezig is met het uitvoeren van JavaScript, hoe trager je site reageert. Door minder of efficiëntere JavaScript te gebruiken, wordt je website sneller en soepeler.

### Passed audits
1. Properly size images
2. Use video formats for animated content
3. Avoid multiple page redirects
4. Enable text compression



***

## Desktop

![image](https://github.com/user-attachments/assets/c9f378ef-2ea2-49ab-8186-5c7a9e7ec16f)

### Verschillen met mobille versie:
**1. Trage LCP en render-blocking resources:** De mobiele versie heeft veel grotere vertragingen in het laden van de belangrijkste inhoud (LCP) en render-blocking resources dan de desktopversie

**2. JavaScript-uitvoering en hoofdthreadwerk:** JavaScript-uitvoering en hoofdthreadwerk zijn significant langzamer op mobiel.


**3. Meer lange hoofdthreadtaken op mobiel:** Mobiele versies hebben veel meer lange taken die de algehele prestaties beïnvloeden.           

(**Lange hoofdthreadtaken**= JavaScript-uitvoering, verwerken van lay-out en andere taken die de browser moet uitvoeren om de pagina weer te geven. Als een taak te lang duurt, blokkeert deze de hoofdthread, waardoor de interactiviteit van de pagina wordt vertraagd en de pagina trager wordt geladen.)


***
# PageSpeed Insights

![image](https://github.com/user-attachments/assets/09f5150f-e405-49d8-8e66-cd65931df059)
![image](https://github.com/user-attachments/assets/e4a36f88-639e-4295-9138-d5938265289e)


De prestatiescore van de desktopversie is veel lager dan de score van de lighthouse test.


***

# WebPageTest

![image](https://github.com/user-attachments/assets/a1491055-eb91-461a-a81f-22e6149c8c00)
