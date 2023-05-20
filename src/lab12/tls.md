# Transport Layer Security (TLS)

TLS este un protocol ce implementeaza partea de criptare discutata in
laboratorul anterior. O sesiune TLS funcționează peste o conexiune TCP. TLS
este responsabil pentru **criptarea** și **autentificarea** pachetelor schimbate
de protocolul de nivel aplicație, în timp ce TCP asigură livrarea fiabilă a
acestui flux de octeți criptat și autentificat. TLS este utilizat de multe
protocoale diferite de nivel aplicație, cel mai cunoscut fiind HTTP (HTTP peste
TLS este numit HTTPS).

Cea mai populara si raspandita **implementare** de TLS se gaseste in
[**OpenSSL**](https://www.openssl.org/). OpenSSL este atat o biblioteca ce implementeaza
protocolul cat si un executabil `openssl -v`.

```
sudo apt install libssl-dev
```

Ilustratia de mai jos prezinta mesajele folosite in protocolul TLS.

<iframe class="is-fullwidth" height="1200" marginheight="0" marginwidth="0" src="sim/tls13.xargs.org/index.html">
</iframe>