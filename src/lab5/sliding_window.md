# Fereastra Glisanta (Sliding Window)

Pentru a folosi un link într-un mod optim, vom folosi tehnica de **fereastră
glisantă (sliding window)**. Vom trimite `window_size` datagrame fără să
așteptăm după un `ACK`,  apoi pentru fiecare `ACK` primit, vom face slide
fereastrei la dreapta.

Următoarea simulare prezintă un schimb de datagrame pentru o fereastra de 5.
Pentru a porni simularea apăsați `Start Simulation`. 

<iframe class="is-fullwidth" height="660" marginheight="0" marginwidth="0" src="sim/index.html">
</iframe>
