# Additive Increase, Multiplicative Decrease (AIMD)

Un posibil algoritm de evitare a congestiei este AIMD. Algoritmul creste fereastra de congestie cu un MSS per RTT.

Exista doua implementari posibile pentru partea de crestere a ferestrei: actualizarea ferestrei la fiecare ACK, sau o data per RTT.

Algoritmul pentru actualizare la fiecare ACK este mai simplu de implementat pentru ca nu necesita mentinerea unei variabile suplimentare care sa detecteze cand a trecut un RTT. Sa presupunem ca fereastra de congestie este mentinuta in octeti. In acest caz, la primirea unui ACK,
fereastra de congestie crește astfel.

```
onAck(bytes_acked - numarul de octeti confirmati de receptor)
    if (CWND < ssthresh) //additive increase
        CWND = CWND + bytes_acked * MSS / CWND
    else //slow start
        CWND = CWND + MSS
```
De-a lungul unui round-trip time, suma bytes_acked va fi egala cu CWND; astfel, cresterea totala va fi MSS per RTT (additive increase).

Atentie: daca toate variabilele folosite sunt intregi, exista riscul ca atunci cand CWND are valori mari, cresterea bytes_acked * MSS sa fie mai mica decat CWND si astfel fereastra sa nu mai creasca! Pentru a evita astfel de erori de rotunjire, se vor folosi valori floating point pentru CWND.

Atunci cand un packet este pierdut, fereastra de congestie este redusa la jumatate (multiplicative decrease). De notat este ca se va reduce fereastra o data per loss event - chiar daca se pierd mai multe pachete intr-un RTT, fereastra este redusa o singura data.

```
onLoss(detectata cu ack-uri duplicate)
    CWND = CWND / 2
    ssthresh = CWND
```

Atunci cand nu primim confirmarea pentru un packet si expira timer-ul, se va executa codul de mai jos care reduce CWND si mai agresiv:

```
onTimeout():
    ssthresh = CWND/2
    CWND = 1 MSS
```

Comportamentul dat de acest algoritm de evitare a congestiei este surprins în figura de mai jos
și se mai numește "dinți de fierastrau". Variabila ssthresh face trecerea dintre Slow Start si Additive Increase. Atunci cand conexiunea incepe, Slow Start va avea valoarea MAXINT. Dupa fiecare pierdere, ssthresh este actualizata pentru a memora o valoare "sigura" a ferestrei de congestie; atunci cand valoarea CWND este sub ssthresh, cresterea este exponentiala. Aceasta asigura ca fereastra creste rapid la inceputul conexiunii pentru a utiliza rapid capacitatea retelei.

![](images/sawtooth.png)
