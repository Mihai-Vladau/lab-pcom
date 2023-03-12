# Exercitii


> **Scheletul laboratorului se regaseste la adresa de
[aici](https://gitlab.cs.pub.ro/pcom/pcom-laboratoare-public/-/tree/master/lab5). Functionalitatea disponibila este descrisa in README.md.**

---
**Note**

In continuare vom folosi Mininet pentru a simula topologia simpla: `sudo python3 topo.py`.

---

**1\.** Scheletul de cod are o implementare simpla de client-server peste UDP
folosind API-ul de sockets. Vom deschide pe router o instanta de
`Wireshark` pentru a studia datagrama trimisa de sender. Cum arata
datagramele trimise de catre sender? Care este portul sursa?

> Pe `h1` vom rula clientul, iar pe `h2` serverul. Routerul ruleaza pe `r0`.

**2** Plecând de la scheletul de cod implementati
protocolul **stop-and-wait** pentru a trimite continutul unui fisier de la sender
la receiver. Fisierul va fi trimis in bucati de maxim 150 bytes. Topologia din
Mininet pe care o vom folosi este urmatoarea:

``` 
             L1               L2
client (h1) <--> router (r1) <--> server (h2)

Link 1 - 10 Mbps, 5ms delay, 0% packet loss
Link 2 - 10 Mbps, 5ms delay, 0% packet loss

h1 IP: 192.168.1.100
h2 IP: 172.16.0.100
```

**3** Pentru a folosi link-ul intr-un mod optim, vom modifica implementarea
de stop-and-wait sa foloseasca o **fereastra glisanta** de dimensiune optima.
Astfel, vom calcula BDP-ul pentru fiecare link si vom alege minimul.
Dimensiunea ferestre optime este `[BDP / datagram_size]`.

**4** Ne vom conecta toti in aceasi retetea (e.g. pe acelasi WiFi) pentru
a trimite fisiere la alti colegi din sala. Nu vom mai rula peste Mininet.
Ne vom **grupa cate doi** pentru a trimite un fisier de la unu la celalalt. 
Mai exact, unul dintre voi va porni un server cu bind pe `INADDR_ANY`
(0.0.0.0), iar clientul va putea trimite catre ip-ul celuilalt un
fisierul. 

---
**Note**

Daca folositi masini virtuale si nu sunteti pe modul Bridge, va
trebui sa faceti port forwarding din setarile masinii. Pentru
a verifica ca sunteti in aceasi retea, folositi `ip address
show`.

---
