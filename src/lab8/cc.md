# Controlul Congestiei


Congestion Window (CWND) reprezinta fereastra de congestie. Aceasta este folosita de
catre sender pentru a evita congestia. In practica, exista si notiunea de **Flow Control** 
prin care transmitatorul incearcasa evite supraincarcarea receptorului prin faptul ca
receptorul isi anunta dimensiunea ferestrei Receiver Window (RWND). Astazi vom considera
RWND >> CWND si vom dezvolta un algoritm de evitare a supraincararii retelei.

sender_window_size = min(CWND, RWND)

Vom folosi Maximum Segment Size (MSS) ca unitate de masura pentru CWND. CWND ne da astfel
\# de octeti unankowledge ce pot fi in zbor.