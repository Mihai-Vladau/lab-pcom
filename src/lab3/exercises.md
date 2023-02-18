## Exerciții

**Pentru laboratorul acesta vom folosi scheletul oferit la adresa:
[lab3](https://gitlab.cs.pub.ro/protocoale-de-comunicatie/pcom-laboratoare-public/-/tree/master/lab3).**

Vom construi un protocol DataLink peste cel de data trecuta, astfel, avem deja
implementata functionalitatea de transmisie de cadre. Avem la dispozitie doua
servicii: `link_recv` si `link_send` ce se ocupa de framing si transmisia
cadrelor. Procolul nostru este **encapsulat** in payload-ul acelui protocol.

```
   |----------------|
   |CHECKSUM|PAYLOAD|
   |----------------|
     \    /
DELIM|PAYLOAD|DELIM -> Laboratorul trecut
```

**1\.** In funcția `simple\_csum` din schelet, implementați algoritmul
de checksum asa cum a fost descris in laborator. Adaugati in header-ul
protocolului campul checksum cu dimensiunea de 1 byte. Receptorul va afisa
`Frame corrupted` atunci cand detecteaza un cadru corupt.

---
**Note**

In scriptul `run_experiment.sh` avem campul `CORRUPTION` care manipuleaza rata
de corupere a pachetelor.

---

**2\.** (4p) Vom modifica implementarea precedenta pentru a folosi **CRC 32** in
loc de checksum. Vom inlocui campul de checksum cu unul de 32 de biti numit
`Frame check sequence` ce va contine valoarea `CRC32` calculata. 

**3\.** (1p) Vom modifica protocolul pentru a realiza o **retransmisie simpla**.
Transmitatorul va trimite un cadru si va astepta un raspuns de la receptor.
Receptorul daca detecteaza un cadru corupt, va trimite un cadru prin care il va
informa pe transmitator de acest lucru (NACK), altfel, **va trimite o confirmare
(ACK)**. Este la latitudinea voastra de cum veti codifica cele doua tipuri de
raspunsuri.

---
**NOTE**
Pentru a depana problemele va recomandam crash
course-ul de
[Debugging](https://ocw.cs.pub.ro/courses/programare/tutoriale/debugging). Nu
uitati de optiunile de compilare precum address sanitization sau valgrind.

---