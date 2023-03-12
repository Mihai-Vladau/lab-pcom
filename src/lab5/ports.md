# Porturi

Porturile sunt conceptul ce ne ajuta sa facem **multiplexare** la nivel
de aplicatie.

In contextul retelelor de comunicatie, un port este un numar asociat unui
proces (nu unui host). Daca un proces doreste sa comunice cu alte procese,
aceasta expune un port, o locatie logica prin care accepta conexiuni si
prin care se realizeaza schimbul de date.

Aceste numere permit aplicatiilor sa partajeze concurent resursele de
retea. Serverul de mail nu asteapta terminarea altor procese ce implica
reteaua (web surfing) pentru a putea trimite un mail la destinatie.

In antetul protocoalelor de nivel transport, portul este 
reprezentat pe 2 bytes: `uint16_t port;`. 

![](images/port.md)

> Mai multe porturi au fost rezervat in procesul de standardiare. Astfel, in
[RFC 1340](https://www.rfc-editor.org/rfc/rfc1340#page-9) gasiti o lista de
porturi care sunt considerate ca fiind rezervate pentru anumite protocoale. De
exemplu, portul 21 este rezervat pentur `File Transfer
Protocol`.
