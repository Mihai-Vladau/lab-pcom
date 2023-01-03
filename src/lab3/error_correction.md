### Coduri corectoare de erori

Am văzut mai sus ca putem detecta erorile de transmisie folosind
algoritmi de checksum. Dar dacă frecventa erorilor pe un canal este prea
mare, avem o alternativă mai buna la retransmiterea datelor?

Un răspuns la aceasta întrebare îl reprezintă codurile corectoare de
erori, acestea codează datele originale astfel încât chiar și în cazul
producerii unui anumit număr de erori, datele originale să poată fi
recuperate.

Un exemplu de cod corector de erori îl reprezintă codarea Hamming.
Aceasta va coda secventele de 4 biți(nibble) în secvente de 7 biți,
intercalând trei biți de paritate. Astfel algoritmul pentru codare
Hamming este:

  - Pornim de la un sir de 4 biți: d1, d2, d3, d4
  - Calculăm biții de paritate astfel(simbolul "^" reprezinta operația
    XOR):

<!-- end list -->

```C
  p1 = d1 ^ d2 ^ d4
  p2 = d1 ^ d3 ^ d4
  p3 = d2 ^ d3 ^ d4
  // Intercalăm biții de paritate cu cei originali: p1, p2, d1, p3, d2, d3, d4
```

Pentru a corecta o eroare în biții transmiși, trebuie sa calculam
sindromul(z), astfel:

```C
 // Pornim de la un sir de 7 biți: r1, r2, r3, r4, r5, r6, r7
 z1 = r1 ^ r3 ^ r5 ^ r7
 z2 = r2 ^ r3 ^ r6 ^ r7
 z3 = r4 ^ r5 ^ r6 ^ r7
 z = (z3 << 2) | (z2 << 1) | (z1 << 0)
```

O data calculat, sindromul ne va indica care bit din cei 7 transmiși a
avut valoarea schimbata. De ex, daca z = 0, înseamna ca sirul a fost
transmis corect, în schimb daca z = 3, înseamnă ca r3 a avut valoarea
schimbata.

**Algoritmul il gasiti mai bine detaliat
[aici](http://homepages.math.uic.edu/~leon/mcs425-s08/handouts/Hamming.pdf)**