## Analyseren
Tijdens het analyseren heb ik de opdracht doorgenomen. 

In onderstaande afbeelding staan 18 verschillende layouts die met CSS gemaakt kunnen worden. De opdracht die we hierbij gekregen hadden was om Grid te leren hoe Grid layouts werken en de 9 basic layouts en 9 advanced layouts te maken in CSS. Voordat ik aan de slag ging met de opdracht heb ik "A Complete Guide to Grid" (https://css-tricks.com/snippets/css/complete-guide-grid/) door genomen. Nadat ik deze guide aandachtig had bestudeerd kon ik beginnen met ontwerpen in de ontwerpfase.

![image](https://user-images.githubusercontent.com/112857487/194274558-afd00c70-009e-4689-9fef-9a26e8bf0a75.png)


**Ik heb de 9 basic layouts op de volgende manier uitgewerkt:**

1. 2 columns en 3 rows
1. 1 columns en 4 rows
1. 2 columns en 3 rows
1. 2 columns en 2 rows
1. 2 columns en 3 rows
1. 3 columns en 2 rows
1. 2 columns en 3 rows
1. 3 columns en 2 rows
1. 2 columns en 3 rows

Ik heb de repository van [the-client-layout-in-css](https://github.com/fdnd-task/the-client-layout-in-css) geforked en heb alle stappen van de development lifecycle doornomen.

## Ontwerpen
In de ontwerpfase ben ik begonnen met het schetsen van de grids. Ik heb in de ontwerpfase 9 schetsen gemaakt van de basic layout uit de opdracht.
De schetsen gaven een goed inzicht om te zien hoeveel columns en rows ik nodig had om de juiste layout te kunnen maken.
Hier onder staan de 9 basic layout schetsenschetsen:

![image](https://user-images.githubusercontent.com/112857487/194522290-67f1678d-50ba-4b82-acc9-52ff8afa050a.png)![image](https://user-images.githubusercontent.com/112857487/194522317-4b213382-9f64-4b19-a33a-66aab57a583f.png)


## Bouwen
**Ik heb gebruikt gemaakt van grid met de volgende CSS properties:**

1. Met grid-template-areas zijn alle elementen binnen het grid gedefinieerd
1. Met grid-template-area zijn de html document elementen op het grid toegepast
1. Met grid-template-columns zijn de waardes van de kolommen aangepast (hoogte)
1. Met grid-template-rows zijn de waardes van de rows aangepast (breedte)

Tijdens de bouwfase heb ik de layout in het <style></style> element in de head van het betreffende html document  geïmplementeerd.

**Hieronder heb ik een voorbeeld van de basic layout 1 neergezet:**
![image](https://user-images.githubusercontent.com/112857487/194277436-0867f700-0004-4635-b217-04894957a3d5.png)

**De namen van de html documenten op het grid zijn in deze opdracht niet veranderd en is overal hetzelfde**
![image](https://user-images.githubusercontent.com/112857487/194277583-78e4ca1b-4041-416f-9a9b-a30df52e1d8f.png)

## Basic 1
`      grid-template-columns: 1fr 2.5fr;
      grid-template-rows: 1fr 5fr 1fr;`

Door 2 kolommen te hebben en 3 rijen kan je met de 5fr het design wat breder maken.
## Basic 2
`      grid-template-columns: 1fr;
      grid-template-rows: 1fr 1fr 5fr 1fr;`

Door 1 kolom te hebben en 4 rijen kan je met de 5fr het design wat breder maken.
## Basic 3
`      grid-template-columns: 1fr 1fr;
      grid-template-rows: 2.5fr 0.6fr 1fr;`

Door 2 kolommen te hebben en 3 rijen kan je met de 0.6fr het design wat smaller en met de 2.5fr wat hoger maken.
## Basic 4
`      grid-template-columns: 10fr 1fr;
      grid-template-rows: 10fr 10fr;`

Door de fr waardes gelijk te maken ontstaan er gelijke hoogtes.
## Basic 5
`      grid-template-columns: 1fr 1fr;
      grid-template-rows: 1fr 5fr 1fr;`

Door 2 kolommen te hebben en 3 rijen kan je met de 5fr het design wat hoger maken.
## Basic 6
`      grid-template-columns: 0.5fr 1fr 0.5fr;
      grid-template-rows: 0.3fr 1fr;`

Door 3 kolommen te hebben en 2 rijen kan je met de 0.3fr in het column het design wat smaller maken.
## Basic 7
`      grid-template-columns: 0.5fr 1fr 0.5fr;
      grid-template-rows: 0.2fr 1fr 0.2fr;`

Door 3 kolommen te hebben en 3 rijen kan je met de 0.5fr het design gelijk maken.
## Basic 8
`      grid-template-columns: 0.5fr 1fr 0.5fr;
      grid-template-rows: 0.5fr 1fr 1fr;`

Door 3 kolommen te hebben en 3 rijen kan je met de 0.5fr het design gelijk maken.
## Basic 9
`      grid-template-columns: 0.7fr 1fr 1fr;
      grid-template-rows: 0.7fr 2fr 0.3fr;`

Door 3 kolommen te hebben en 3 rijen kan je met de 2fr het design wat hoger maken.

## Integreren
Tijdens het integreren heb ik mijn werk via een commit push naar Github gedaan zodat mijn werk online terug te vinden is. Daarna heb ik mijn respository online gezet via Github Pages zodat mijn werk ook via een link te bezoeken is. Bij de eerste paar layouts moest ik nog een beetje uitvogelen hoe het werkte maar na de eerste paar kreeg ik het goed onder de knie. De advanced layouts zijn nog wel lastig. Ik ben tot advanced 2 gekomen.

Link naar al mijn Grid Layouts: https://wesleyschorel.github.io/the-client-layout-in-css/src/

## Testen
Ik ben tijdens de testfase naar mijn repository gegaan en heb via de link gekeken of alle grids werkte. De layouts die ik gemaakt had werkte zoals het zou moeten. Ik heb bij sommige klasgenoten gekeken hoe zij hun layouts gemaakt hadden en zag dat het aantal columns en rows verschillend kan zijn maar toch hetzelfde resultaat kan opleveren.