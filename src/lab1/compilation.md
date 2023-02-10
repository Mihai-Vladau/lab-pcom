
# Compilare

Sistemul de operare Unix/Linux dispune de un compilator pentru compilarea
fișierelor scrise în C, numit **gcc**. Pentru C++ vom folosi `g++`, tot gcc. Să
presupunem că avem un fișier sursă numit `hello.cpp`. Compilarea standard a
acestui fișier este `g++ hello.cpp`. 

Ca rezultat se obține un fișier `a.out` care se poate executa. Dacă însă
compilăm folosind `g++ hello.cpp -o hello` se va obține fișierul executabil
`hello`.

Pentru fisiere C, vom folosi `gcc`.

- Opțiunea **-g** va permite obținerea unui executabil care va conține
informații de debug. Această opțiune este utilă în combinație cu un program de
debugging cum ar fi gdb.


---
**NOTE**

Pentru a detecta accesările invalde la memorie, vom compila programul nostru cu
address sanitization (ASAN) folosind următorul flag: `-fsanitize=address`. Mai
mult, pentru a evita undefined behavior vom folosi `-fsanitize=undefined`.
Aceste opțiuni sunt utile pentru a ne asigura că programul scris de noi nu are
bug-uri ascunse. **Recomandăm rularea codului cu aceste opțiuni înainte de a face
submisii la teme.**

---