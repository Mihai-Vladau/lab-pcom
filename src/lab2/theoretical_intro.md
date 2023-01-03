# Notiuni teoretice

Astăzi vom lucra la nivelul legăturii de date sau datalink. Vom folosi
terminologia sender/receiver pentru a ne referi la cele două dispozitive
care sunt conectate. Am văzut la curs faptul că nivelul physical ne pune
la dispoziție un serviciu pentru a trimite un flux de biți între două
dispozitive direct conectate. Prin urmare, ne putem imagina un nivel
data-link naiv, care presupune că toate perechile de dispozitive sunt
conectate direct. De ex, o rețea de telefonie fără centrală. Dar, ce ne
facem dacă vrem să conectăm 1000 de dispozitive(e.g. WiFi)? Dar
1000000?. O optimizarea ar fi adăugarea unor cabluri partajate de mai
multe semnale. Astfel, apare conceptul de frame, o unitate de transmisie
delimitată în timp pe un mediu fizic.