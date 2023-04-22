# Additive Increase, Multiplicative Decrease (AIMD)

Un posibil algoritm de evitare a congestiei este AIMD. La primirea unui ACK,
fereastra de congestie crește cu `1 / CWND`, astfel pe ` Rount Time Trip (RTT)`, CWND crește cu
1 MSS.

```
onAck()
    CWND = CWND + 1 / CWND
    # CWND creste cu 1 MSS pe RTT
```

```
on3DuplicateACK()
    CWND = CWND / 2
```

```
onTimeout():
    CWND = 1 MSS
```

Comportamentul dat de acest algoritm de evitare a congestiei este surprins în figura de mai jos
și se mai numește "dinți de fierastrau".

![](images/sawtooth.png)
