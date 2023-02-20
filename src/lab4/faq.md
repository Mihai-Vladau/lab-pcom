# FAQ

- Daca aveti eroarea de mai jos trebuie sa instalati **openvswitch-testcontroller** ` raise Exception( 'Could not find a default OpenFlow controller' )`

- In cazul in care aveti eroarea de mai jos rulati comanda **pkill ovs-test** `Exception: Please shut down the controller which is running on port 6653:`

- Cum pot reprezenta o adresa IP in memorie? `uint32_t`

- Valorile primite pe retea nu coincid cu valorile la care ma asteptam. 

- Cum extrag header-ul IP dintr-un pachet de tip msg? 
```C
struct iphdr *ip_hdr = (struct iphdr *)(packet.payload + sizeof(struct ether_header));
```

- Cum pot vedea traficul de pe o interfata a unui host sau router? Folosind `Wireshark` 

- Cum afisez interfetele unui dispozitiv? Din terminalul dispozitivului `ip addr show`
  
- Ce face daca se trimit multe pachete duplicate? **make distclean** din Linux si **make distclean && make** din cadrul terminalului deschis pentru router.
