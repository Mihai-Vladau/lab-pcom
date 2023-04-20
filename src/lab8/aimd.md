# Additive Increase, Multiplicative Decrease (AIMD)

Unul din primii algoritmi dezvoltati pentru a realiza controlul congestiei este AIMD.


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