# Multiplexare I/O

Serverul din cadrul laboratorului trecut putea să lucreze cu un număr fixat de clienți, respectând o ordine strictă a operațiilor. 
La început, acesta apela `accept()` pentru toți clienții (1 sau 2), apoi primea și trimitea date pe sockeții activi (într-o anumită ordine). 
Altfel, ar apărea o problemă atunci când serverul se află blocat într-un apel `accept()` și
totuși dorește să și primească date cu `recv()` în același timp. 
Situația devine și mai complicată dacă dorim ca serverul să funcționeze cu un număr variabil de clienți, care să se poată conecta/deconecta la/de la server oricând, chiar și după ce alți clienți au început să trimită/primească date.

În cazul clienților, am văzut la laboratorul precedent că aveau, de asemenea, o ordine precisă a operațiilor: 

1. citire de la tastatură
1. trimitere pe socket
1. citire de pe socket
1. afișare. 

Din acest motiv, când primul client trimitea un mesaj, cel de-al doilea nu îl primea până nu trimitea
și el un mesaj la rândul lui.

Am întâlnit trei tipuri de apeluri blocante, care sunt de fapt citiri
din descriptori (de sockeți sau fișiere):

1. `accept()` - citire de pe socketul inactiv pe care ascultă serverul
1. `recv()` / `recvfrom()` - citire de pe sockeți activi
1. `scanf()` / `gets()` / `read(0, ...)` - citire de la tastatură.

După cum am putut vedea, toate situațiile prezentate sunt generate, de fapt, de o problemă comună: un program se află blocat într-o citire pe un descriptor, dar primește date pe un alt descriptor. 
Avem nevoie, deci, de un mecanism care să ne permită să citim exact de pe descriptorul pe care au venit date.

Soluția este reprezentată de funcția `select()`, care ajută la controlarea mai multor descriptori (de fișiere sau sockeți) în același timp. 
Pentru mai multe informații, putem accesa [man 2 select](http://man7.org/linux/man-pages/man2/select.2.html).

```c
#include <sys/time.h>
#include <sys/types.h>
#include <unistd.h>

int select(int nfds, fd_set *readfds, fd_set *writefds, fd_set *exceptfds, struct timeval *timeout);
```

Argumentele funcției *select()*:

1. `numfds` - valoarea cea mai mare + 1 a unui descriptor din oricare cele 3 mulțimi
1. `readfds` - mulțimea cu descriptori de citire
1. `writefds` - mulțimea cu descriptori pentru scriere
1. `exceptfds` - mulțimea cu descriptori pentru care sunt în așteptare excepții
1. `timeout` - timpul maxim în care apelul *select()* trebuie să întoarcă (daca este *NULL*, se blochează până când apare un eveniment pe cel puțin un descriptor).

Apelul `select()` primește ca argumente pointeri spre trei mulțimi de
descriptori:

1. de citire
1. de scriere 
1. de excepții

Dacă utilizatorul nu este interesat de anumite condiții, argumentul corespunzător va fi setat la `NULL` (la server, pe noi ne interesează doar mulțimea de citire).


---
**Apel**

Atenție, `select()` modifică mulțimile de descriptori: după apel, ele vor conține numai descriptorii pe care s-au primit date.
Astfel, trebuie să ținem copii ale mulțimilor originale.

---

Fiecare mulțime de descriptori este, de fapt, o structură care conține un tablou de măști de biți. 
Dimensiunea tabloului este dată de constanta `FD\_SETSIZE` (o valoare uzuală a acestei constante este 1024 pentru lucrul cu descriptori mai mari de aceasta valoare, recomandam
[poll()](http://man7.org/linux/man-pages/man2/poll.2.html)). 
Pentru lucrul cu mulțimile de descriptori preluate ca argumente de apelul
`select()`, se pot folosi o serie de macro-uri:

  - `void FD\_ZERO(fd\_set \*set)*` - șterge în întregime mulțimea de descriptori de fișiere `set`
  - `void FD\_SET(int fd, fd\_set \*set)` - adaugă descriptorul `fd` în mulțimea `set 
  - `void FD\_CLR(int fd, fd\_set \*set)` - șterge descriptorul `fd` din mulțimea `set`
  - `int FD\_ISSET(int fd, fd\_set \*set)` - testează dacă descriptorul
    `fd` aparține sau nu mulțimii `set`; întoarce o valoare diferită de 0 in caz afirmativ

Timeout-ul este de tipul `struct timeval`, care are definiția următoare:

``` C
#include <sys/time.h>
struct timeval {
  long    tv_sec;         /* seconds */
  long    tv_usec;        /* microseconds */
};
```

Un exemplu de server TCP ce folosește apelul `select()` pentru multiplexare se află în arhiva suport a acestui laborator. 
În mulțimea de citire a serverului se află inițial descriptorul pentru socketul inactiv. Apoi, pe măsură ce se conectează clienții, în mulțime vor fi adăugați și descriptorii pentru sockeții activi (cei pe care se
trimit/primesc date la / de la clienți).

---
**Note**

Functia **send** va intrerupe programul daca este apelata cu un descriptor de fisiere al unei conexiuni inchise. 
Pentru a evita acest efect pasati ca parametru **flags**, valoarea: **MSG\_NOSIGNAL**

---
