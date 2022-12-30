
# Compilare

Sistemul de operare Unix/Linux dispune de un compilator pentru
compilarea fișierelor scrise în C, numit **gcc**. Pentru C++ vom folosi
`g++`. Să presupunem că avem un fișier sursă numit
<span class="underline">hello.c</span>. Compilarea standard a acestui
fișier este `gcc hello.c`. 

Ca rezultat se obține un fișier a.out care se poate execută. Dacă însă
compilăm folosind `gcc hello.c -o hello` se va obține fișierul executabil hello.

Compilatorul gcc suportă o serie de opțiuni de compilare:

  - Opțiunea *-g* va permite obținerea unui executabil care va conține
    informații de debug. Această opțiune este utilă în combinație cu un
    program de debugging cum ar fi gdb.


---
**NOTE**

Pentru a detecta accesele invalide la memorie, vom
compila programul nostru cu ASAN folosind următorul flag:
`-fsanitize=address`. Mai mult, pentru a evita undefined behavior vom
folosi `-fsanitize=undefined`. Aceste opțiuni sunt utile pentru a ne
asigura că programul scris de noi nu are bug-uri ascunse. \</note\>

---