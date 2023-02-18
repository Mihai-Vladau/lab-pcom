# Longest Prefix Match

Routerul trebuie sa implementeze algoritmul de **longest prefix match**.
Etapele algoritmului sunt urmatoarele:

  - Routerul cauta in tabela de rutare intrarile care fac match pe
    adresa destinatie a pachetului IPv4 sau IPv6 primit.
  - Dintre toate rutele pe care s-a facut match in etapa anterioara,
    este aleasa ruta cea mai specifica (adica ruta cu prefixul cel mai
    lung). Daca doua rute au aceeasi specificitate, se va folosi ruta cu
    cel mai mic metric.

![](images/lpm.png)