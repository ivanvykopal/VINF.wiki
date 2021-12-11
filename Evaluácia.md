Vyhodnotenie sme vykonali nad 10 dopytmi a porovnávanie sme vykonali voči [Freebase-easy](https://freebase-easy.cs.uni-freiburg.de/browse/). Avšak táto stránka pracuje ešte so starším datasetom, čo môže v konečnom dôsledku ovplyvniť naše výsledky. Zároveň, čo sme si pri evaluácii všimli je, že Freebase-easy nevyhľadáva len podľa jednotlivých tokenov, čo v prípade dopytu **title:“jimmy mann”** vrátilo aj výsledok: Jimmy Manning. Týchto prípadov bolo viac, čo spôsobuje nižšie hodnotenie nami implementovaného systému.

Pri dopyte 7 a to konkrétne **type:holiday AND title:christmas** máme nízku hodnotu presnosti z dôvodu, že náš systém vrátil viac dokumentov ako Freebase-easy a to konkrétne o 38 dokumentov viac, avšak dokumenty, ktoré vrátil porovnávaný systém vrátilo aj naše riešenie.

Dopyty prostredníctvom, ktorých sme naše riešenie evaluovali:

1. title:ootaki
2. title:Tilkkutäkki
3. type:person AND title:obama
4. title:“jimmy mann”
5. title:“fc spartak”
6. type:“film actor” AND title:sandler
7. type:holiday AND title:christmas
8. type:politician AND title:pellegrino
9. title:“fernando sánchez”
10. title:pendray

Výsledky vyhodnotenia:

![Vyhodnotenie](https://github.com/ivanvykopal/VINF/blob/master/Vyhodnotenie.png)