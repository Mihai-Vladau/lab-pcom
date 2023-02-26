# FAQ

- Cum extrag header-ul IP dintr-un pachet de tip msg? 
```C
struct iphdr *ip_hdr = (struct iphdr *)(packet.payload + sizeof(struct ether_header));
```

- Ce face daca se trimit multe pachete duplicate? **make distclean** din Linux si **make distclean && make** din cadrul terminalului deschis pentru router.
