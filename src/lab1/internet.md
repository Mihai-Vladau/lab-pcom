# Internetul

Complexitatea internetului a crescut rapid, dacă la începutul anilor
1970 internetul se rezuma la comunicarea peste un cablu între două
dispozitive printr-un protocol simplu, în doar câțiva ani complexitatea
a crescut enorm. In figura de mai jos vedem precursorul internetului de
astăzi,
[ARPANET](https://www.cybertelecom.org/notes/internet_history70s.htm).

![](images/arpanet_1970_map.png)

![](images/2_28.png) Vom vedea cum plecând de la ceva foarte
simplu, precum trimiterea unui bit(0 sau 1) folosind un semnal electric
care poate lua doar două valori 0V sau 5V, ajungem la a trimite mesaje
în partea cealaltă a globului și interconectarea a zeci de miliarde de
dispozitive.

Pentru a modela cât mai ușor arhitectură internetului, cercetătorii de
la acel timp au propus diferite modele de referință, dintre acestea Open
Systems Interconnection (OSI), modelul propus de Huber Zimmemann, a fost
cel mai influent. Totuși, în practică, modelul dominant de referință
folosit este TCP/IP. În figura de mai jos putem vedea cele două modele
de referință și o serie de protocoale la fiecare nivel. La laborator vom
avea o abordare bottom-up. Vom porni de la protocoale simple pentru a
conecta două calculatoare și vom ajunge la a implementa protocoale de
nivel aplicație, precum HTTP, folosit astăzi mai ales de web browsers.
Pentru o buna dezvoltare a protocoalelor, acestea sunt descrise in
documente numite [Request for
Comment](https://en.wikipedia.org/wiki/Request_for_Comments) (RFC), de
exemplu [RFC 791](https://datatracker.ietf.org/doc/html/rfc791) descrie
protocolul IP.

![](/images/osi_tcp.jpg)