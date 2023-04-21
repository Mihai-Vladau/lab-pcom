# Additive Increase, Multiplicative Decrease (AIMD)

Un posibil algorithm de evitare a congestiei este AIMD. La primirea unui ACK,
fereastra de congestie creste cu `1 / CWND`, astfel pe `RTT`, CWND creste cu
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

Comportamentul dat de acest algoritm de evitare a congestiei este surprins in figura de mai jos
si se mai numeste "dinti de fierastra"

![](images/sawtooth.png)
