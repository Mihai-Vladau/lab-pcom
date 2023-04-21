# Controlul Congestiei

Am vazut in laboratoarele precedente ca dimensiunea ferestrei transmitatorului
era egala calculata in functie de BDP, in cazul in care consideram ca
dimensiunea maxima a unui segment, **Maximum Segment Size (MSS)**, atunci am
putea calcula dimensiunea optima a ferestri ca fiind `MSS / BDP`. Totusi, **ce
facem atunci cand avem mai multi transmitatori ce impart acelasi link?**


Fie urmatoarea topologie in care avem 2 transmitatori care impart un link catre H3.

![](images/cc_example.png)

Daca atat H1 cat si H2 ar avea un throughput de transmisie de 50 Mb/s, atunci am
ajunge la 100 Mb/s pe link-ul catre H3 ce are o capacitate de doar 50 Mb/s.
Acest lucru va rezulta in pierderea segmentelor si retransmisia.

Pentru a evita acest colaps al retelei cauzat de congestie, transmitatorul
va trebui sa isi limiteze dimensiunea ferestre de transmisie. In acest
scop, introducem **Congestion Window (CWND)** ce reprezinta fereastra de
congestie.

```
sender_window_size = min(CWND,  MSS/BDP)
```
Vom folosi Maximum Segment Size (MSS) ca unitate de masura pentru CWND. CWND ne
da astfel \# de octeti unankowledge ce pot fi in zbor. In cele ce urmeaza vom
discuta diferiti algoritmi de actualizare a CWND.
