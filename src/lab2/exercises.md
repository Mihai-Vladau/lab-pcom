# Exercitii
In cele ce urmeaza vom incerca sa dam un raspuns practic la intrebarea: **Cum face expeditorul codarea cadrelor (frames) astfel încât receptorul să le poată extrage eficient din fluxul de biți pe care îl primește de la nivelul fizic?**

1\. (3p) Calculați bandwidth-ul și latency-ul pentru următoarele medii
de transmisie:

``` 
   * Mesagerie pe baza de porumbei. În trecut, porumbeii erau folosiți pentru a transporta mesaje intre doua locații. Presupunem că vrem să trimitem un USB de 16 GB din București pana la Cluj (400 km). Calculați bandwidth și latency pentru un porumbel care zboară cu 80 km/h
   * [[https://en.wikipedia.org/wiki/Pneumatic_tube|Tub pneumatic]]. Introduse in secolul 19, tuburile pneumatice au fost folosite pentru a transmite mesaje urgente intre clădiri sau chiar orașe. Capsula atinge o viteză de 8 m/s în tranzit. Presupunând că trimitem un HDD de 2 TB din clădirea automaticii către rectorat(200m), calculați bandwidth-ul și latency-ul.
```

2\. (4p) Vrem sa implementam un mic protocol de nivel datalink care
folosește tehnica byte stuffing pentru a trimite mesaje de tip string.
Laboratorul poate fi implementat atât in C cat si C++. **Mediul de
transmisie este ideal, nu exista pierderi sau coruperi de mesaje**.
**Scheletul laboratorului se găsește
[aici](https://gitlab.cs.pub.ro/protocoale-de-comunicatie/pcom-laboratoare-public/-/tree/master/lab2),
tot acolo se găsește și un README.md cu funcționalitatea disponibila**.
Avem la dispoziție următorul API expus de către nivelul Physical 
```C
// Trimite un caracter celuilalt capăt prin nivelul fizic
int send_byte(char c);
/* Primește un caracter de la celalalt capăt, dacă nu a fost nimic
transmis, returnează un caracter aleator */
char recv_byte(); 
```

---
**NOTE**

Executați scriptul `./run_experiment.sh` pentru a
observa un demo al funcționalitaților disponibile. Îl puteți folosi în
testarea codului, acesta pornind simulatorul de data link, rulând `./recv`
si `./send`.

---

3\. (2p) Acum ca am reușit sa trimitem primele noastre frame-uri care
conțin șiruri de caractere, vrem sa extindem funcționalitatea pentru a
trimite data in format binar. Vrem să trimitem următoarea structura de
date.

```C
struct Packet {
int size; /* size inainte lui payload pentru a sti dinainte dimensiunea
*/
char payload[30];
int sum;
};
```

---
**NOTE**

Un sir de caractere precum `char buffer[1024]` reprezintă un
sir de bytes, astfel putem face operații precum `(struct Packet) buffer`
sau `memcpy(buffer, &packet, sizeof(struct Packet)`.

---

4\. (1p)
Vrem sa masuram latency-ul pentru a transmite un frame de 100 bytes si
unul de 300. In sender vom trimite un frame ce contine un timestamp, in
receiver vom masura latenta(diferenta de timp intre timestamp si timpul
curent). Ce observam? (Puteti folosi orice metoda de masurare a timpului
precum cele prezente [articolul
urmator](https://levelup.gitconnected.com/8-ways-to-measure-execution-time-in-c-c-48634458d0f9).
