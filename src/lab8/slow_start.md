# Slow Start

Algoritmul de Slow Start proneste cu o valoare a `CWND = 1 MSS` si o dubleaza pentru fiecare
ACK primit pana la detectia primului loss.

**Trecerea la AIMD**. Introducem un prag (threshold), `ssthresh` dupa care o sa trecem la utilizarea algoritmului AIMD pentru
actualizarea CWND. Initial `sstresh` are o valoare mare, dar la fiecare timeout acesta este actualizat
`ssthresh = CWND/2`. Atunci cand `CWND > sstresh` transmitatorul face trecerea la AIMD.

![](images/slow_start.png)
