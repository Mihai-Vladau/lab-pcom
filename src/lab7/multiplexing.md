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

Din acest motiv, când primul client trimitea un mesaj, cel de-al doilea nu îl primea până nu trimitea și el un mesaj la rândul lui.

Am întâlnit trei tipuri de apeluri blocante, care sunt de fapt citiri
din descriptori (de sockeți sau fișiere):

1. `accept()` - citire de pe socketul inactiv pe care ascultă serverul
1. `recv()` / `recvfrom()` - citire de pe sockeți activi
1. `scanf()` / `gets()` / `read(0, ...)` - citire de la tastatură.

După cum am putut vedea, toate situațiile prezentate sunt generate, de fapt, de o problemă comună: un program se află blocat într-o citire pe un descriptor, dar primește date pe un alt descriptor. 
Avem nevoie, deci, de un mecanism care să ne permită să citim exact de pe descriptorul pe care au venit date.

Soluția este reprezentată de funcția `poll()`, care ajută la controlarea mai multor descriptori (de fișiere sau sockeți) în același timp. 
Pentru mai multe informații, putem accesa [man 2 poll](https://man7.org/linux/man-pages/man2/poll.2.html).

```c
#include <poll.h>

int poll(struct pollfd *fds, nfds_t nfds, int timeout);
```

Argumentele funcției *select()*:

1. `fds` - mulțimea de file descriptori monitorizați
1. `nfds` - numărul de elemente din vectorul `fds`
1. `timeout` - timpul maxim în care apelul `poll()` trebuie să întoarcă, exprimat în milisecunde. (o valoare negativă specifică o așteptare indefinită până la apariția unui eveniment, în timp ce o valoare nulă presupune întoarce imediată a apelului de `poll()`).

Structura pollfd este definită în sys/poll.h: 

```c
#include <sys/poll.h>
 
struct pollfd {
     int fd;        /* file descriptor */
     short events;  /* evenimente solicitate */
     short revents; /* evenimente apărute */
};
```

În cadrul structurii pollfd avem: 

* `events` este o mască de biți în care se specifică evenimentele urmărite de `poll` pentru descriptorul `fd`:
  * `POLLIN` - există date ce pot fi citite
  * `POLLOUT` - se pot scrie date

* `revents` este, de asemenea, o mască de biți completată de kernel 
  * cu evenimentele apărute în momentul în care apelul se întoarce(`POLLIN`, `POLLOUT`) 
  * cu valori predefinite (`POLLERR`, `POLLHUP`, `POLLNVAL`) pentru situații speciale.

În caz de succes, funcția returnează un număr diferit de zero reprezentând numărul de structuri pentru care `revents` nu e zero (cu alte cuvinte toți descriptorii cu evenimente sau erori).

Se returnează 0 dacă a expirat timpul (timeout milisecunde) și nu a fost selectat nici un descriptor. 

În caz de eroare se returnează `-1` și se setează `errno`. De asemenea, funcția `poll` poate fi întreruptă de semnale, caz în care va întoarce `-1` și `errno` va fi setat la `EINTR`. 

* Avantaje poll:

  * setul de descriptori nu trebuie reconstruit la fiecare apel poll.

* Dezavantaje poll:

  * ineficiență - la apariția unui eveniment, trebuie parcurs tot setul de descriptori pentru a găsi descriptorul pe care a apărut evenimentul;
  * la fiecare apel, același set de descriptori (care poate fi mare) este copiat în kernel și înapoi.

### Exemplu de folosire poll

```c
#define MAX_PFDS        32
 
[...]
struct pollfd pfds[MAX_PFDS];
int nfds;
int listenfd, sockfd;        /* listener socket; connection socket */
 
nfds = 0;
 
/* read user data from standard input */
pfds[nfds].fd = STDIN_FILENO;
pfds[nfds].events = POLLIN;
nfds++;
 
/* TODO ...  create server socket (listener) */
 
/* add listener socket */
pfds[nfds].fd = listenfd
pfds[nfds].events = POLLIN;
nfds++;
 
while (1) {        /* server loop */
    /* wait for readiness notification */
    poll(pfds, nfds, -1);
 
    if ((pfds[1].revents & POLLIN) != 0) {
        /* TODO ... handle new connection */
    }
    else if ((pfds[0].revents & POLLIN) != 0) {
        /* TODO ... read user data from standard input */
    }
    else {
        /* TODO ... handle message on connection sockets */
    }
}
[...]
```

