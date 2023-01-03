## Bit stuffing

Cum nivelul fizic ne permite transmisia de date la nivel de bit, ne
punem problem de a trimite cantități mai mari de date deodată. Soluția
acestei probleme o reprezinta bit stuffing. Mai exact, folosim
`01111110` ca și delimitator intre frame-urile de biți pe care vrem sa
le trimitem.

De exemplu, dacă vrem sa trimitem `0100` atunci o sa îl codam ca și
`01111110|0100|01111110`.

Cum vom proceda daca vrem sa trimitem `01111110`? 

---
**NOTE**
01111110|011111010|01111110

---