# Sockets

In cadrul laboratorului nu vom implementa protocolul UDP ci vom folosi
implementarea existenta din kernel-ul de Linux. Acest lucru se
realizeaza prin intermediul API-ului de sockets. Un socket este un canal
generalizat de comunicare intre procese, reprezentat in Unix print-un
descriptor de fisiere\*. El ofera posibilitatea de comunicare intre
procese aflate pe masini diferite intr-o retea.

\* Un file descriptor este un handle prin care un proces comunica cu
resursele sistemului.

![](images/processes.png)

In continuare, se vor prezenta principalele functii pentru manipularea
socketilor,
