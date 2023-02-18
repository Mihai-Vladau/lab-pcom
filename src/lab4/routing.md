# Routing

TODO: Ben eater IP example and why we need it

În primele laboratoare am implementat protocoale de nivel DataLink
pentru a comunica între două dispozitive. Astăzi vom face o implementare
priliminara a protocolului IP de nivel Network pentru a permite
comunicarea la distanță folosind dispozitive de rutare. În cadrul
laboratorului vom implementa dată plane-ul unui router simplu. Dacă dată
plane-ul se ocupă cu procesarea pachetelor, control plane-ul se referă
la procesul de populare al tabelelor de rutare. Un router are mai multe
interfețe și poate recepționa datagrame pe oricare dintre acestea.
Routerul trebuie să transmită pachetul mai departe în funcție de
mulțimea de reguli din tabela de rutare. În general, tabela de rutare
conține următoarele informații:

  - Interfata pe care trebuie sa trimita pachetul
  - Adresa IPv4 sau IPv6 a urmatorului hop
  - Prioritatea rutei(metric)

Se cere implementarea procesului de forward pe baza unei tabele statice.
Nu trebuie sa implmentati algoritmii de populare a tabelei de rutare
precum RIP, OSPF, BGP.