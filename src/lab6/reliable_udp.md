# Retransmisie peste UDP

In laboratorul precedent am dezvoltat un protocol simplu cu fereastra glisanta peste un link ideal. 
Totusi, in realitate, **link-urile au pierderi**. Astazi, vom dezvolta un alt protocol peste UDP cu retransmisie.
Acesta va asigura transferul corect de date intre un server si un client peste un link care pierde date.

> In acesta laborator, unitatea de transmisie pe care o vom folosim este **segmentul**.
