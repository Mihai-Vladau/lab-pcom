# Controlul Congestiei

Am văzut în laboratoarele precedente că dimensiunea ferestrei transmițătorului
era egală, calculată în funcție de BDP, în cazul în care considerăm că
dimensiunea maximă a unui segment, **Maximum Segment Size (MSS)**, atunci am
putea calcula dimensiunea optimă a ferestrei ca fiind `MSS / BDP`. Totuși, **ce
facem atunci când avem mai mulți transmițători ce împart același link?**

Fie următoarea topologie în care avem 2 transmițători care împart un link către H3.

![](images/cc_example.png)

Dacă atât H1 cât și H2 ar avea un throughput de transmisie de 50 Mb/s, atunci am
ajunge la 100 Mb/s pe link-ul către H3, ce are o capacitate de doar 50 Mb/s.
Acest lucru va rezulta în pierderea segmentelor și retransmisia.

Pentru a evita acest colaps al rețelei cauzat de congestie, transmițătorul
va trebui să își limiteze dimensiunea ferestrei de transmisie. În acest
scop, introducem **Congestion Window (CWND)**, ce reprezintă fereastra de
congestie.

```
sender_window_size = min(CWND,  MSS/BDP)
```

Vom folosi Maximum Segment Size (MSS) ca unitate de măsură pentru CWND. CWND ne
dă astfel # de octeți unacknowledged ce pot fi în zbor. În cele ce urmează vom
discuta diferiți algoritmi de actualizare a CWND.
