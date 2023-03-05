# UDP

Serviciu neorientat conexiune: nu se stabileste o conexiune intre client si
server.  Asadar, serverul nu va asteapta apeluri de conexiune, ci asteapta
direct datagrame de la clienti. Acest tip de comunicare este intalnit in
sistemele client-server in care se transmit putine mesaje si in general prea rar
pentru a mentine o conexiune activa intre cele doua entitati. (Un exemplu in
acest caz este DNS-ul).

Nu se garanteaza ordinea primirii mesajelor si nici prevenirea pierderilor
pachetelor. UDP-ul se utilizeaza mai ales in retelele in care exista o pierdere
foarte mica de pachete si in cadrul aplicatiilor pentru care pierderea unui
pachet nu este foarte grava (Un exemplu: aplicatiile streaming video).

Are un overhead foarte mic, in comparatie cu celelalte protocoale de transport
(Are un header de 8 bytes, in comparatie cu TCP-ul care are minim 20 bytes)
