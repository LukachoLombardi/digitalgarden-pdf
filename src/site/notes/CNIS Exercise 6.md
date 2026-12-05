---
{"dg-publish":true,"permalink":"/cnis-exercise-6/","dg-note-properties":{}}
---

# A6.1
## 1.\left(\right)
The sequence numbers are (in this order from t=1 to t=5): 72,376,680,984,1288
## 2.
376,680,984,x,984
## 3.
1592,1896,2200,x,x (fast retransit limit not reached)

# E6.1
<iframe src="/img/user/Xournal++/XNIS%20Exercise%206.pdf" width="100%" height="900px" title="XNIS Exercise 6" style="border:1px solid #ccc;"></iframe>

# E6.2
- 289
- 289
- 249
# E6.3
$[k-14, k+13]$
# E6.4
## a)
The Congestion Avoidance phase is the mode that TCP Reno switches to after the Slow Start phase. It then uses a combination of TCP Tahoe's AIMD behaviour and its own algorithm, called Fast Recovery. AIMD is always applied in the CA phase when no congestion is present - increasing cwnd linearly. 

TCP Reno's CA phase uses AIMD's exact congestion window control - halving ssthresh (+3 for the duplicate ACKs), resetting cwnd and going back to Slow Start - only in case of RTO congestion detection. 

On congestion detection due to fast retransit (receiving 3 duplicate ACKs), cwnd is instead halved together with ssthresh instead of getting reset, and proceeds increasing like in AIMD (no Slow Start). 

TCP Tahoe, in contrast, applies AIMD's MD/Slow Start behaviour in both detection cases, meaning RTO and FT detection both trigger it.
## b)
- Connection in CA phase, no congestion triggered.
- AIMD will keep growing cwnd by 1 until link is exhausted
- Packet size $=1500\times 8\,bit$, Link Bandwidth $= 10^{7}\,\frac{bit}{s}$ 
- $R = W \times \frac{MSS}{RTT}$ (with R as throughput, W as window size, MSS as Message Size and RTT as Round Trip Time)
- Looking for W: $W = R \times \frac{RTT}{MSS} = 10^{7}\frac{bit}{s} * \frac{0.15s}{12000bit} = 125$
- So: The link is exhausted at a cwnd of $125$. Any more, and the total data $W \times MSS$ transmitted per $RTT$ would overshoot the bandwith
- AIMD will still increase before detecting a packet drop, so the max window size reached will be $126$
## c)
- CA phase will keep growing cwnd until it is $126$
- Assuming congestion handling is always Fast Recovery (half cwnd, keep ssthresh, AI instead of Slow Start)
- cwnd, ssthresh will jump back to $126/2 = 63$
- cwnd will grow linearly towards $126$ again
- This cycle will keep repeating, meaning cwnd is on mean $63 + (126-63) \div 2 = 63 + 63 \div 2 = 63 + 31.5 = 94.5$ 
- Mean throughput is then the mean window size times MSS per RTT: $R_{mean} = 94.5 \times \frac{12000bit}{0.15s} = 7,560,000 \frac{bit}{s} = 7.56 Mbps$
## d)
Note: Phases are defined as containing all cwnd sizes whose proceeding size is still determined using the same phase algorithm
### 1.
TCP is in Slow start during $[0,4),[22,25)$ ($21$ marks the switch into SS, at $22$ the Slow Start algorithm is actually active)
### 2.
CA mode is active during $[5,15),[16,18),[25,32),[33,40]$ (Gaps are transitions)
### 3.
FR happens at $15,18,32$
### 4.
RTO congestion detection happens at $21$
### 5.
FR congestion detection happens at $15,18,32$
### 6.
ssthresh changes at $15,18,21,32$ (all transitions into FR or SS)