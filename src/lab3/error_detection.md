# Detectarea și corectarea erorilor de transmisie

În timpul transmisiei de date pot apărea erori. Acestea pot sa se
manifeste ca biți a căror valoare a fost schimbata într-un cadru. De
exemplu, dacă am trimite șirul de biți 11111111 pe un cablu, din cauza
interferentelor electromagnetice ultimul bit ar putea avea valoarea
schimbata și am primi șirul 11111110 în loc. In general, pentru a putea
transmite date peste un mediu imperfect vom folosi una din urmatoarele
metode

  - detectarea erorilor si retransmisia atunci cand latenta este mica
  - corectarea erorilor de transmisie atunci cand latenta este mare(e.g.
    trimitem un frame intre pamant si marte cu o latenta medie de 20 de
    minute)