# Exerciții

> **Scheletul laboratorului se regaseste la adresa de
[aici](https://gitlab.cs.pub.ro/pcom/pcom-laboratoare-public/-/tree/master/lab8).
Funcționalitatea disponibilă este descrisă în README.md. În continuare, vom folosi Mininet pentru a simula o topologie de tip dumbell: `sudo python3 topo.py`.**

```bash
sudo apt install python3-pip
sudo pip3 install matplotlib
```
Va punem la dispozitie un script de python, `run_client.py` care ruleaza un client de iperf si deseneaza un grafic interactiv cu throughput-ul si congestion window-ul (cwnd) clientului. Adresa IP a lui h2 este `ip address show -> 192.168.0.100`. Din `topo.py` puteti modifica parametrii link-urilor.

**1.** Pe `h2` rulati un server de iperf. Pe `h1` rulati scriptul `run_client.py` si urmariti graficul. Dupa
30 de secunde deschideti pe `h3` un al doilea client de iperf. Urmariti cele doua grafice, ce se intampla cu
thrghouput-ul si cwnd?

**2.** Vom reproduce scenariul anterior, doar ca pe h1 vom rula scriptul `run_client.py`, iar pe h3
vom porni `n` instante de clienti. Ce putem spune ca se intampla in acest caz?

**3.** De data aceasta vom rula doua servere iperf pe `h2`, unul de UDP si unul de TCP. Pe `h1` vom
rula `run_client.py`, iar pe `h3` vom rula un client de UDP cu un bandwidth (-b) cu valori cuprinse
intre 1 Mb - 10 Mb. Ce observam?

**4.** Vom modifica `topo.py` ca pe conexiunea lui `h3` la router sa avem un delay de n ms si packet loss p = 5%. De pe `h1` vom rula `run_client.py`. Ce valoare va avea CWND in functie de delay-ul p? Dar throughput-ul
in functie de Round Trip Time (RTT) si MSS?

**5.** Vom face un client de iperf. Acesta este un simplu program ce se conecteaza la un server, trimite un numar de bytes pentru `t` secunde si la final afiseaza thrghouput-ul.
