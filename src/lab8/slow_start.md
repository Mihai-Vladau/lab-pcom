# Slow Start

Algoritmul de Slow Start proneste cu o valoare a `CWND = IW * MSS` unde IW reprezinta Initial Window si este setat la 10, conform RFC6928.
La fiecare confirmare primita, Slow Start creste fereastra cu un MSS. Astfel, fereastra se dubleaza in fiecare round-trip time in timpul slow start (dupa 1RTT ea va ajunge 20MSS, dupa inca unul 40MSS, etc.) Slow start se incheie atunci cand se detecteaza congestie in retea, fie ca urmare a pierderii unui pachet, fie atunci cand reteaua indica explicit congestia cu ajutorul ECN (explicit congestion notification).

**Trecerea la AIMD**. Introducem un prag (threshold), `ssthresh` dupa care o sa trecem la utilizarea algoritmului AIMD pentru
actualizarea CWND. Initial `sstresh` are o valoare mare, dar la fiecare timeout acesta este actualizat
`ssthresh = CWND/2`. Atunci cand `CWND > sstresh` transmitatorul face trecerea la AIMD.

![](images/slow_start.png)
