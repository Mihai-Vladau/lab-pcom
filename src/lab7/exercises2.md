# Exercitii

Pornind de la codul disponibil
[aici](https://gitlab.cs.pub.ro/protocoale-de-comunicatie/pcom-laboratoare-public/-/tree/master/lab8),
aveți de implementat următoarele cerințe:

1.  Modificați programul client astfel încât să se comporte ca în
    laboratorul trecut (să citească de la tastatură și să trimită
    serverului, apoi să primească de la server și să afișeze).
    Modificați și programul server astfel încât să funcționeze cu 2
    clienți: să trimită clientului 1 ce a primit de la clientul 2 și
    invers.
2.  Modificați programul client astfel încât să multiplexeze între
    citirea de la tastatură (vom adăuga descriptorul 0 în mulțimea de
    citire pentru *select()*) și citirea de pe socket. Din acest moment,
    eliminăm neajunsul ordonării acțiunilor clienților.
3.  Modificați programul server ca să funcționeze cu mai multi clienți.
    Clienții vor trimite în mesaj și destinația mesajului (acest lucru
    se poate face și fără modificarea codului clienților, vedeți
    exemplul). În cadrul acestui laborator, putem folosi descriptorul
    socketului întors de *accept()* ca identificator pentru un client
    (în aplicații reale, clienții nu au acces la aceste valori).
    Exemplu: clientul cu socketul 5 poate trimite (mesaj citit de la
    tastatură) "4 ce mai faci", iar serverul parsează mesajul și îl
    trimite clientului conectat pe socketul 4 (puteți să lucrați și cu o
    structură de mesaj).
4.  **(Bonus)** Modificați programul server ca să trimită (la
    conectarea) clienților lista cu clienții deja conectați, apoi să
    trimita clienților conectați update-uri despre ce client a mai
    intrat/ieșit din sistem (puteți să folosiți același sistem de
    identificatori pentru clienți ca la punctul 3).
