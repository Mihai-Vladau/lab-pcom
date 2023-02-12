# Exercitii
In cele ce urmeaza vom punele bazele unui mic protocol de nivel DataLink peste un **mediu fizic**
ideal (fara pierderi/coruperi). Laboratorul poate fi implementat atât in C cat si C++.

**Scheletul laboratorului se găsește
[aici](https://gitlab.cs.pub.ro/protocoale-de-comunicatie/pcom-laboratoare-public/-/tree/master/lab2),
tot acolo se găsește și un README.md cu funcționalitatea disponibila**.


1\. (4p) Vrem sa implementam un protocol de nivel datalink care folosește
tehnica byte stuffing pentru a trimite siruri de caractere ca payload. Avem la
dispoziție următorul API expus de către nivelul Physical. Momentan avem
transmisie Point-to-Point.

```C
// Trimite un caracter celuilalt capăt prin nivelul fizic
int send_byte(char c);
/* Primește un caracter de la celalalt capăt, dacă nu a fost nimic
transmis, returnează un caracter aleator */
char recv_byte(); 
```

---
**NOTE**

Executați scriptul `./run_experiment.sh` pentru a observa un demo al
funcționalitaților disponibile. Îl puteți folosi în testarea codului, acesta
pornind simulatorul de data link, rulând `./recv` si `./send`.

---

2\. (2p) Acum ca am reușit sa trimitem primele noastre frame-uri care
conțin șiruri de caractere, vrem sa extindem funcționalitatea pentru a
include si un identificator al destinatiei. Avem mai multe dispozitive
legate la acelasi cablu si fiecare este identificat printr-un intreg.

Structura de date de mai jos reprezinta continutul frame-ului pe care vrem sa il trimitem.
Avem size ce reprezinta numarul de bytes folositi din cei 30 transmisi, id reprezinta destinatia
si source id-ul nostru.

```C
struct Packet {
	int size; /* size inainte lui payload pentru a sti dinainte dimensiunea
	*/
	int dest;
	int source;
	char payload[30];
};
```

---
**NOTE**

Un sir de caractere precum `char buffer[1024]` reprezintă un
sir de bytes, astfel putem face operații precum `(struct Packet) buffer`
sau `memcpy(buffer, &packet, sizeof(struct Packet)`.

---

3\. (1p)
Vrem sa masuram latency-ul pentru a transmite un frame de 100 bytes si
unul de 300. In sender vom trimite un frame ce contine un timestamp, in
receiver vom masura latenta(diferenta de timp intre timestamp si timpul
curent). Ce observam? (Puteti folosi orice metoda de masurare a timpului
precum cele prezente [articolul
urmator](https://levelup.gitconnected.com/8-ways-to-measure-execution-time-in-c-c-48634458d0f9).
