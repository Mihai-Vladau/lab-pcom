# Procesul de forward


Procesul de forward constă în primirea unui pachet, investigarea tabelei
de rutare, descoprirea rutei corespunzătoare și rutarea pachetului,
adică transmiterea pachetului mai departe conform rutei.

Procesul complet de forwarding este urmatorul:

1.  Routerul primeste un pachet apeland functia get\_packet.
2.  Routerul face LPM pentru a gasi urmatorul hop.
3.  In cazul in care nici o intrare din tabela nu face match, ruterul
    arunca datagrama.
4.  Pentru IPv4, este verificat checksum-ul. Daca acesta este incorect,
    pachetul este aruncat.
5.  Routerul decrementeaza campul TTL din header-ul IPv4 sau Hop Limit
    pentru IPv6. In cazul in care TTL sau Hop Limit sunt 0 sau mai mici,
    pachetul este aruncat. Se recalculeaza checksum-ul la acest pas,
    doar pentru IPv4
6.  Routerul face update la adresa MAC sursa a pachetului in adresa
    proprie inainte de a il trimite la urmatorul HOP si adresa MAC
    destinatie a urmatorului HOP.
7.  Routerul foloseste functia `send_packet` pentru a trimite pachetul la
    next hop.

<iframe class="is-fullwidth" height="700" marginheight="0" marginwidth="0" src="slides/forwarding.html">
</iframe>

Rutele se găsesc în tabela de rutare și constau din două elemente:

    partea de match: adresa de rețea destinație (adresă și mască de rețea)
    partea de acțiune: următorul dispozitiv de rutare (next hop) (sau interfața de ieșire)

În momentul în care un dispozitiv care rutează (un ruter) primește un
pachet, extrage adresa IP destinație, localizează adresa de rețea
destinație în tabela de rutare și apoi rutează (dirijează, retransmite)
pachetul către următorul ruter (next hop). Procesul se reia pe următorul
ruter până când pachetul ajunge la destinație.

Rutarea este un proces care are loc la nivelul 3 (Rețea) din stiva OSI,
lucrând cu adresa IP.

Tabela de routare din cadrul laboratorului va fi structurata ca in
exemplul de mai jos.

    Prefix      Mask                                 Next hop    Metric Interface
    192.168.0.0 255.255.255.0                        192.168.0.2 100    0
    192.168.1.0 255.255.255.0                        192.168.1.2 100    1
    192.168.2.0 255.255.255.0                        192.168.2.2 100    2
    192.168.3.0 255.255.255.0                        192.168.3.2 100    3