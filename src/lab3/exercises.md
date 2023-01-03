### Exerciții

Pentru laboratorul acesta veți folosi scheletul oferit la adresa:
[lab3](https://gitlab.cs.pub.ro/protocoale-de-comunicatie/pcom-laboratoare-public/-/tree/master/lab3)

1\. (5p) In funcția inet\_csum din schelet, implementați algoritmul
Internet Checksum, asa cum a fost descris in laborator. Verificați ca au
fost transmise corect pachetele. **In scriptul `run_experiment.sh` avem
campurile CORRUPTION care manipuleaza rata de corupere a pachetelor.**

2\. (3p) In funcția hamming\_4to7 din schelet, implementați codarea
Hamming, cum a fost descrisa in laborator. Ca input veti primi un byte
ce are ultimii 4 biti setati la nibbleul ce trebuie codat, restul
bitilor vor fi 0. La output veti returna un byte cu utlimii 7 biti
setati la valoare codata a inputului.

---
**NOTE**

Vom folosi [bitmasks](https://www.learn-c.org/en/Bitmasks)
pentru a lucra la nivel de biti.

---

3\. (2p) In funcția `hamming_7to4` din schelet (in `send.c`), implementati
decodarea Hamming, cum a fost descrisa în laborator Inputul și outputul
vor fi interschimbate fata de cele de la exercițiul 1. Deocamdată nu
este necesara calcularea sindromului sau corectarea erorilor.

4\. (1p) In funcția `hamming_7to4` din schelet (in `recv.c`), implementați
corectarea erorilor folosind sindromul. Adaugați erori la poziții
aleatoare în pachete. Tratând atât cazul în care are loc o eroare pe
octet, cat și mai multe. Observați daca checksum-ul încă este corect.

---
**NOTE**
Pentru a depana problemele va recomandam crash
course-ul de
[Debugging](https://ocw.cs.pub.ro/courses/programare/tutoriale/debugging).

---