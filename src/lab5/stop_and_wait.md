# Stop-And-Wait

Un protocol foarte simplist pe care il putem dezvolta peste protocolul UDP se numeste **Stop-and-Wait**. In imaginea de mai jos avem o reprezentare grafica a acestui protocol. Presupunem ca nu exista pierderi pe link-urile dintre host si receiver.

![](images/stop_and_wait.png)

Transmitatorul, trimite o datagrama UDP, asteapta confirmarea de la transmitator, iar apoi trimite urmatoarea datagrama UDP. ACK-ul este tot o datagrama, doar ca aceasta nu cara date ci doar confirma primirea datagramei anterioara.

Protocolul nostru simplu, are totusi o problema, **nu foloseste link-urile
optim**.  Daca noi am avem un link de 500 GB/s intre Sender si Receiver, atunci
protocolul in forma actuala ar folosi sub 0.1% din banda deoarece o datagrama
UDP poate avea cel mult 65467 bytes (64 KBytes, maximul impus de protocolul IP).
Pentru a rezolva aceasta problema, a fost dezvoltata tehnica de **fereastra
glisanta**.
