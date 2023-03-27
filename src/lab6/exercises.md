# Exercitii

> **Scheletul laboratorului se regaseste la adresa de
[aici](https://gitlab.cs.pub.ro/pcom/pcom-laboratoare-public/-/tree/master/lab6).
Functionalitatea disponibila este descrisa in README.md. In continuare vom
folosi Mininet pentru a simula o topologie simpla: `sudo python3 topo.py`.**

**1.** Vom dezvolta un protocol simplu de retransmisie. Vom trimite o datagrama,
daca primim un ACK trimitem datagrama cu secventa precedenta + 1. De asemenea,
folosind `timerfd`, daca nu am primit ACK, vom retransmite ultima datagrama.
Vom rula Wireshark pe router pentru a face depanarea.

**2.** Vom extinde implementarea precedenta de protocol pentru a folosi
tehnica de fereastra glisanta. Vom implementa Go-Back-N.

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
