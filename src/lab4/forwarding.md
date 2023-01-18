# Procesul de forward

<iframe class="is-fullwidth" height="700" marginheight="0" marginwidth="0" src="slides/forwarding.html">
</iframe>

Procesul de forward constă în primirea unui pachet, investigarea tabelei
de rutare, descoprirea rutei corespunzătoare și rutarea pachetului,
adică transmiterea pachetului mai departe conform rutei.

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

Ulterior, pentru bonus tabela va contine si intrari IPv6.

    fd00::0:0   ffff:ffff:ffff:ffff:ffff:ffff:ffff:: fe80::0:2   100    0
    fd00::1:0   ffff:ffff:ffff:ffff:ffff:ffff:ffff:: fe80::1:2   100    1
    fd00::2:0   ffff:ffff:ffff:ffff:ffff:ffff:ffff:: fe80::2:2   100    2
    fd00::3:0   ffff:ffff:ffff:ffff:ffff:ffff:ffff:: fe80::3:2   100    3
