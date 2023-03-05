# Fereastra Glisanta (Sliding Window)

Pentru a folosi un link intr-un mod optim, vom folosi tehnica de **fereastra
glisanta (sliding window)**. Vom trimite `window_size` datagrame fara sa
asteptam dupa un `ACK`,  apoi pentru fiecare `ACK` primit, vom face slide cu
fereastra la dreapta.

Urmatoarea simulare prezinta un schimb de datagrame pentru o fereastra de 5.
Pentru a porni simularea apasati `Start Simulation`. 

<iframe class="is-fullwidth" height="650" marginheight="0" marginwidth="0" src="sim/index.html">
</iframe>

> Nu avem nevoei de un numar de secventa pentru ca nu avem retransmisie (link ideal)

