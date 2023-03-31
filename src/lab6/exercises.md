# Exercitii

> **Scheletul laboratorului se regaseste la adresa de
[aici](https://gitlab.cs.pub.ro/pcom/pcom-laboratoare-public/-/tree/master/lab6).
Functionalitatea disponibila este descrisa in README.md. In continuare vom
folosi Mininet pentru a simula o topologie simpla: `sudo python3 topo.py`.**

Header-ul protocolului pe care il dezvoltam astazi este urmatorul. Protocolul
il implementam peste UDP.

```
|Seq Number|Length|
```

**1.** Vom dezvolta un protocol simplu de retransmisie. Vom trimite o un
segment, daca primim un ACK trimitem segmentul cu secventa precedenta + 1. Vom
folosi o optiune speciala pe socket pentru a seta un timer de o secunda pe el.
Astfel, daca recv nu primeste date intr-un anume timp, o sa expire timer-ul si
o sa retransmitem toate segmentele din fereastra in cazul in care nu am primit
ACK dupa o secunda.

```c
struct timeval timeout;      
timeout.tv_sec = 1;
timeout.tv_usec = 0;

if (setsockopt (sockfd, SOL_SOCKET, SO_RCVTIMEO, &timeout,
	sizeof timeout) < 0
error("setsockopt failed\n");
```

> Vom rula Wireshark pe router pentru a face depanarea.

**2.** Vom extinde implementarea precedenta de protocol pentru a folosi
tehnica de fereastra glisanta. Vom implementa Go-Back-N. Vom calcula dimensiunea
ferestrei de transmisie in functie de lungimea de banda si latenta.

<img src="images/Go-Back-N.png"   height="500">

**3** Ne vom conecta toți în aceași rețea (e.g. pe acelasi WiFi) pentru
a trimite fișiere către alți colegi din sala. Nu vom mai rula peste Mininet.
Ne vom **grupa câte doi** pentru a trimite un fișier de la unul la celalalt. 
Mai exact, unul dintre voi va porni un server cu bind pe `INADDR_ANY`
(0.0.0.0), iar clientul va putea trimite catre ip-ul celuilalt fisierul. 

---
**Note**

Dacă folosiți mașini virtuale și nu aveți rețeaua pe modul Bridge, va
trebui să faceți port forwarding din setarile hypervisorului. Pentru
a verifica dacă sunteți în aceeasi retea, folositi `ip address
show` și confirmați că adresa este din același subnet cu cel al gazdei.

---
