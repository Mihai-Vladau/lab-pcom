# Exercitii bonus

3\. (Bonus). Implementați un protocol ce folosește sliding window,
precum [go-back-n sau selective
repeat](https://www.computer-networking.info/2nd/html/principles/reliability.html#go-back-n-and-selective-repeat).
Vă recomandăm simulatorul
[acesta](https://www2.tkn.tu-berlin.de/teaching/rn/animations/gbn_sr/)
pentru a întelege mai bine funcționalitatea.

4\. (Bonus). Pentru topologia de mai sus și valorile date pentru
L1 și L2, care este dimensiunea optimă a ferestrei sender-ului?

---
**Note**

Putem folosi urmatoarea forumlă pentru a determina dimensiunea
în Mb: `Optimal size = (bandwidth of the link in Mb/s) x (delay in
seconds)`. Cunoscând (în funcție de protocolul de nivel 3) dimensiunea maximă a unei datagrame UDP putem calcula
dimensiunea optima a ferestrei.

---
