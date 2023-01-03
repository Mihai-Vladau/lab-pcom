### Testare

Pentru testare vom folosi utilitarele puse la dispozitie de linux pe cei
4 hosti precum si cele doua teste automate. Reteaua simulata are
urmatoarea structura:

![topology.png](images/topology.png)

Testele vor verifica conectivitatea intre toate perechile de hosti atat
pentru IPv4,cat si pentru IPv6(exclunzand loopback).

Exmplu de output pentru comanda **python topo.py**

```console
root@l4:~/lab4-rezolvare# python topo.py 
*** Error setting resource limits. Mininet's performance may be affected.
*** Creating network
*** Adding controller
*** Adding hosts:
host0 host1 host2 host3 router 
*** Adding switches:

*** Adding links:
(host0, router) (host1, router) (host2, router) (host3, router) 
*** Configuring hosts
host0 host1 host2 host3 router 
*** Starting controller
c0 
*** Starting 0 switches

ping PASSED
ping6 PASSED
*** Starting CLI:
mininet>
```
Din terminal vom putea rula terminale pentru fiecare host:

``` Bash
mininet> host1 xterm&
```

Din terminalul deschis de pe host1 vom putea rula `wireshark`

```Bash
sudo wireshark&
```

De asemenea, putem rula routerul implementat manual:

    mininet> router xterm&

Din terminalul deschis

```Bash
killall router
make
# Vom putea vedea output-ul de la printf
./router
```