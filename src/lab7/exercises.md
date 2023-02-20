# Exerciții

Pentru implementarea cerințelor, vom porni de la [acest schelet de
cod](https://gitlab.cs.pub.ro/protocoale-de-comunicatie/pcom-laboratoare-public/-/tree/master/lab7).
Treceți cu atenție peste scheletul de cod.

1.  Scrieți o aplicație client-server TCP în care serverul se va
    comporta ca ecoul clientului (echo server). Într-o buclă, clientul
    citește un string de la tastatură, îl trimite serverului, așteaptă
    răspuns de la server și îl afișează. Serverul trimite înapoi
    clientului același lucru pe care îl primește de la el. Atât serverul
    cât și clientul primesc ca argumente adresa și portul serverului.
2.  Folosind Wireshark, interceptați pachetele TCP trimise de catre
    client si server. Ce semnifica primele trei pachete? Pentru ce sunt
    folosite primele trei pachete? De ce nu putem folosi doar doua? Care
    este numarul de secventa de la care incepe clientul sa trimita?
3.  Completați codul serverului de mai sus astfel încât să funcționeze
    cu 2 clienți (ambele apeluri de *accept()* trebuie făcute înainte de
    primul *send()* sau *recv()*). Serverul va intermedia un fel de chat
    între cei doi clienți: va primi ceva de la un client și va trimite
    celuilalt, și reciproc. Trebuie avută atenție la ordinea operațiilor
    (scriere și citire de pe socket) atunci când rulați clienții (în
    laboratorul viitor, vom folosi în server un mecanism de multiplexare
    care va elimina acest inconvenient; clienții nu vor mai trebui să
    scrie și să citească de pe socket într-o anumită ordine).
4.  Împreună cu alți colegi din aceiași rețea (e.g. pe același WiFi),
    incercați să vă conectați între voi.
