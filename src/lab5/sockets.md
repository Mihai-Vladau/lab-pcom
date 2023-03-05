# Sockets

In cadrul laboratorului nu vom implementa protocolul UDP ci vom folosi
implementarea existenta din kernel-ul de Linux. Acest lucru se realizeaza prin
intermediul API-ului de sockets. Network stack-ul din Linux se ocupa de parsarea
si interactiunea cu datagramele UDP, noua returnandune doar continutul
datagramei.

Un socket este un canal generalizat de comunicare intre procese, reprezentat in
Unix print-un descriptor de fisiere.  El ofera posibilitatea de comunicare intre
procese aflate pe masini diferite intr-o retea.


![](images/processes.png)