Prompt:

Log format and caveats
* The logs have no wall-clock timestamps. Use line order only.
* "Timestamp" in the logs means the epoch timestamp inside the protocol for a CID, not a clock time.
* Only log 1 has [replicaN] prefixes. In the other logs, attribute lines to a replica only where an "I am:N" or "from replica N" field allows it, and say when you are inferring.
* Some lines are spliced with client output. Report the lines you could not parse.
* Give line numbers for every claim.

can you analyze those logs based on those topics

1. you can focus on measurable differences:

* consensus progress and consensus IDs (CID)
* PROPOSE, WRITE, and ACCEPT related events
* decisions or executed requests
* timeout-related events
* leader-change related events
* warnings, errors, or unusual messages

2. for each consensus ID identify which replica is the first to send a write message and which replica is the last to send a write message. Do the same for accept messages. Make statistics and plots. Compare these patterns between the different logs and support the result with evidence. Identify if one of the replicas behaves differently from the others and support every result with evidence.

3. can you analyze them based on view? Is there any match between the log entries and the views? Look at which views have the same pattern. What is the ordering in which votes are received? Does any replica often come first or last in the vote order? (A "view" here means the regency, the leader, and the epoch timestamp. The membership view "ID:0" is the same in all logs.)

4. can you analyse the leader change and timeout to those files

5. can you analyze those four logs the ordering of events:
core chain is **PROPOSE → WRITE quorum → ACCEPT → ACCEPT quorum → local decision → ordered application execution → client reply**. Timeout/STOP/SYNC is a recovery branch that can restart the same CID at a higher timestamp, not a replacement for that normal chain.
Relationships:
The relationship between these events is that a valid PROPOSE from the expected leader makes the replicas enter the WRITE phase. Each replica then sends a WRITE message for the proposed value. When a replica observes a sufficient WRITE quorum for the same value, it can move to the ACCEPT phase and send an ACCEPT message. After enough matching ACCEPT messages are collected, the replica can make a local decision for that consensus instance. The decided request is then delivered to the application in order, executed, and finally a reply is returned to the client.
If the request does not complete normally, a timeout can occur. A timeout does not necessarily mean that the consensus has failed immediately. The request can first be forwarded to the leader, and if it is still pending, the system can start a leader change. The recovery ordering is **timeout → STOP → STOPDATA → SYNC → resume the same CID at a higher timestamp → WRITE → ACCEPT → DECIDE**. A new regency represents a new leader-change period, while the higher timestamp represents a new attempt for the same consensus ID. (There are no wall-clock timestamps in the logs. "Timestamp" here means the epoch timestamp.)

6. Regency analysis
Background (to be checked against the logs, not assumed): in BFT-SMaRt the leader of a regency is the replica with ID = regency mod N. "Sending STOP" lines carry no replica ID, so who started a leader change must be inferred from the order of the received messages ("from replica N").

* How many regencies does each log have (installed, and attempted but never installed)? If a log has no regency change, say so.
* Did anything in a regency behave differently from the normal chain (PROPOSE, WRITE quorum, ACCEPT quorum, decision)? Treat regency 0 in a log without leader change as the normal case.
* Did any regency fail or stall? Give the evidence first (lines, senders, counts, "Last regency / next regency" pairs, a message such as "Last regency: 1, next regency: 1" means the replica did not advance), then a labeled hypothesis.
* Which replica was the leader in each regency, and was the leader replaced? Did the replaced leader keep acting as leader?
* Did any replica respond late in a regency, or respond first or last often? Mark the answer as inferred where the sender is not tagged.
* Which replicas started the leader change and which joined after receiving STOPs from others? How many distinct replicas sent STOP for each regency, and was the join threshold (F+1) reached?
* Did a regency that was not installed affect the decisions of later CIDs?

Output
* Start with a short summary, then one table per log, then evidence with line numbers. State explicitly when a log has no regency events.
* Save the scripts, CSV files (one per question, with named columns) and one plot per question, and state what each file contains.) do everything  how match tokens)


answer:
# **Comparative analysis of the four BFT-SMaRt logs**

## **Executive summary**

The four logs exhibit two main consensus execution patterns: normal consensus operation under replica 0 and consensus recovery through a leader change from replica 0 to replica 1.

The most significant findings are:

- **All four logs reach CID 999**, with a recorded decision for every CID from 0 to 999.
- **Logs 1 and 3 have no regency-change or timeout events.** They represent the normal consensus execution case.
- **Logs 2 and 4 experience a stall during CID 0 at epoch timestamp 0.** Both recover CID 0 at timestamp 1 following the installation of regency 1.
- **Log 4 is the only log with an attempted but uninstalled regency 2.** Replica 1 is the only observed sender of STOP messages for that regency. Despite repeated STOP retransmissions, subsequent consensus instances continue to reach decisions.
- **The current leader tends to send WRITE messages first.** This behaviour shifts from replica 0 to replica 1 after the leader change. ACCEPT message ordering is considerably more evenly distributed.
- There is evidence of a leader-dependent ordering pattern, but insufficient evidence to classify any replica as permanently slow or faulty.
- Log 1 contains character-level corruption and damaged replica prefixes in addition to client-output splicing. Its parsed event counts must therefore be treated as observed lower bounds.

Every statistical result is supported by the line-numbered CSV files generated from the original logs.

## **Complete analysis package**

Python scripts, line-numbered CSV datasets, statistical results, parsing audits and six plots.

**Consensus analysis package.zip**

All generated analysis files

&#x20;Download

Download the complete analysis package

## **Log identification and methodology**

| Log   | Original filename           |
| ----- | --------------------------- |
| Log 1 | `main(20261201-142649).log` |
| Log 2 | `main_2(10).log`            |
| Log 3 | `main_3(10).log`            |
| Log 4 | `main_4(10).log`            |

The analysis uses one-based physical line numbers and preserves the original file ordering.

Important methodological distinctions:

- **Send order:** ordering of explicitly identified `Sending WRITE` and `Sending ACCEPT` records.
- **Receive order:** ordering of recorded incoming messages. For Logs 2–4, this represents merged log ordering, not the receive order at an individually identified replica.
- **Epoch timestamp:** protocol timestamp associated with a CID, not elapsed time.
- **Protocol view:** the combination of regency, leader and epoch timestamp.
- **Complete order:** all four distinct replica identities are observable. Incomplete orders are excluded from the primary first/last statistical comparisons.
- **ACCEPT send marker:** the explicitly attributed `Sending ACCEPT message` line. Actual speculative ACCEPT broadcasting is a separate event and is not necessarily logged in the same order.

All four logs use membership view ID 0, with four replicas and a configured fault tolerance of one, as shown at lines 11–21, 23–33, 35–45 and 46–56 in each log.

The expected WRITE and ACCEPT quorum is three votes. The leader-change join threshold considered in this analysis is F+1 = 2 distinct replicas.

# **1. Measurable differences between the four logs**

## **Log 1 — Normal consensus, leader 0**

| Measurement                   | Observed result |
| ----------------------------- | --------------- |
| Physical lines                | 127,966         |
| Distinct CIDs                 | 1,000           |
| Decided CIDs                  | 1,000           |
| PROPOSE receptions            | 3,979           |
| Identified WRITE sends        | 3,996           |
| Identified ACCEPT sends       | 3,991           |
| Local decision records        | 3,995           |
| Application execution records | 3,914           |
| Client returned-value records | 857             |
| Out-of-context messages       | 4,511           |
| Timeout records               | 0               |
| Leader changes                | 0               |
| Regencies                     | 0 only          |

**There are no regency-change events in Log 1.**

Evidence includes lines 84–210 for the first consensus instance and lines 127928–127965 for the final consensus instance.

The lower event counts relative to the other logs should not be interpreted directly as missing protocol operations because the file contains damaged and overwritten text.

## **Log 2 — Successful leader change**

| Measurement                        | Observed result |
| ---------------------------------- | --------------- |
| Physical lines                     | 128,229         |
| Distinct CIDs                      | 1,000           |
| Decided CIDs                       | 1,000           |
| PROPOSE receptions                 | 4,000           |
| Identified WRITE sends             | 4,000           |
| Recovery WRITE sends, unidentified | 4               |
| Identified ACCEPT sends            | 4,002           |
| Local decision records             | 4,000           |
| Application execution records      | 4,000           |
| Client returned-value records      | 1,000           |
| Out-of-context messages            | 4,881           |
| Timeout records                    | 6               |
| Request forwarding records         | 4               |
| Installed regencies                | 0, 1            |

Evidence: CID 0 initially stalls at lines 76–157, timeout and recovery occur at lines 163–258, and decisions resume at lines 301–322.

## **Log 3 — Normal consensus, leader 0**

| Measurement                   | Observed result |
| ----------------------------- | --------------- |
| Physical lines                | 128,128         |
| Distinct CIDs                 | 1,000           |
| Decided CIDs                  | 1,000           |
| PROPOSE receptions            | 4,000           |
| Identified WRITE sends        | 4,000           |
| Identified ACCEPT sends       | 4,000           |
| Local decision records        | 4,000           |
| Application execution records | 4,000           |
| Client returned-value records | 1,000           |
| Out-of-context messages       | 4,818           |
| Timeout records               | 0               |
| Leader changes                | 0               |
| Regencies                     | 0 only          |

**There are no regency-change events in Log 3.**

Evidence: the complete CID 0 execution appears at lines 84–211. The final CID decisions and application executions appear at lines 128100–128126.

Log 3 provides the cleanest baseline for comparison with the recovered consensus instances.

## **Log 4 — Successful recovery followed by an uninstalled regency**

| Measurement                        | Observed result |
| ---------------------------------- | --------------- |
| Physical lines                     | 129,668         |
| Distinct CIDs                      | 1,000           |
| Decided CIDs                       | 1,000           |
| PROPOSE receptions                 | 4,000           |
| Identified WRITE sends             | 4,000           |
| Recovery WRITE sends, unidentified | 4               |
| Identified ACCEPT sends            | 4,002           |
| Local decision records             | 4,000           |
| Application execution records      | 4,000           |
| Client returned-value records      | 1,000           |
| Out-of-context messages            | 4,773           |
| Timeout records                    | 7               |
| Request forwarding records         | 4               |
| STOP retransmissions               | 188             |
| Installed regencies                | 0, 1            |
| Attempted but uninstalled regency  | 2               |

Evidence: lines 163–229 show the leader-change activity, lines 230–339 show successful CID 0 recovery, and lines 129648–129668 show continued regency-2 STOP retransmission near the end of the file.

## **Comparison of consensus progress**

### **Local decision records**

Log 1

3,995

Log 2

4,000

Log 3

4,000

Log 4

4,000

Expected count for 1,000 CIDs and four local decisions per CID: 4,000. Log 1 has incomplete textual evidence.

Although Logs 2 and 4 experience recovery events, neither exhibits a reduction in the total number of recorded local decisions compared with Log 3.

The additional ACCEPT messages in Logs 2 and 4 originate from the unsuccessful epoch-0 attempt for CID 0. Both logs contain two initial ACCEPT send records followed by four ACCEPT send records during recovery.

Evidence:

- Log 2: lines 105, 115, 246, 253, 265 and 280.
- Log 4: lines 102, 116, 253, 257, 263 and 278.

### **Files for Question 1**

Event-level CSV with original line numbers · Summary CSV · Consensus activity plot

# **2. First and last replica to send WRITE and ACCEPT messages**

For this analysis, each consensus attempt is identified by its CID and epoch timestamp. This prevents messages from an unsuccessful attempt from being mixed with messages from a successful recovery attempt.

The per-CID dataset contains all 4,002 observed consensus attempts across the four logs, including the two additional recovery attempts.

## **2.1 Example: CID 0 in every log**

| Log | Epoch | WRITE send order     | ACCEPT send order  |
| --- | ----- | -------------------- | ------------------ |
| 1   | 0     | 0 → 3 → 1 → 2        | 0 → 2 → 1 → 3      |
| 2   | 0     | 0 → 3 → 1 → 2        | 0 → 1 → incomplete |
| 2   | 1     | Unidentified senders | 0 → 1 → 3 → 2      |
| 3   | 0     | 0 → 1 → 3 → 2        | 0 → 2 → 1 → 3      |
| 4   | 0     | 0 → 1 → 3 → 2        | 0 → 1 → incomplete |
| 4   | 1     | Unidentified senders | 1 → 2 → 3 → 0      |

### **Supporting evidence**

| Log / epoch | WRITE lines, in order | ACCEPT lines, in order |
| ----------- | --------------------- | ---------------------- |
| 1 / 0       | 87, 101, 104, 107     | 114, 127, 133, 145     |
| 2 / 0       | 84, 87, 100, 124      | 105, 115               |
| 2 / 1       | 221, 226, 236, 258    | 246, 253, 265, 280     |
| 3 / 0       | 96, 101, 107, 110     | 115, 131, 132, 144     |
| 4 / 0       | 84, 91, 94, 105       | 102, 116               |
| 4 / 1       | 230, 235, 245, 265    | 253, 257, 263, 278     |

An important finding is that replica 2 sends WRITE last during the initial CID 0 attempt in all four logs. However, it does not consistently send ACCEPT last.

This demonstrates why WRITE ordering and ACCEPT ordering must be examined separately.

## **2.2 WRITE first-sender statistics**

The following statistics cover the main operating regency of each log and include only complete, identified, four-replica WRITE orders. For Logs 2 and 4, this means CIDs 1–999.

### **Percentage of consensus instances in which each replica sends WRITE first**

Replica 0

Replica 1

Replica 2

Replica 3

**Log 1**

996 complete orders

71.2%

9.1%

11.1%

8.5%

**Log 2**

999 complete orders

13.1%

62.5%

12.6%

11.8%

**Log 3**

1000 complete orders

61.8%

11.4%

12.8%

14.0%

**Log 4**

999 complete orders

11.4%

62.5%

13.2%

12.9%

| Log | Replica 0 | Replica 1 | Replica 2 | Replica 3 | Sample size |
| --- | --------- | --------- | --------- | --------- | ----------- |
| 1   | **709**   | 91        | 111       | 85        | 996         |
| 2   | 131       | **624**   | 126       | 118       | 999         |
| 3   | **618**   | 114       | 128       | 140       | 1,000       |
| 4   | 114       | **624**   | 132       | 129       | 999         |

### **Interpretation**

In Logs 1 and 3, replica 0 sends WRITE first in 71.2% and 61.8% of complete orders, respectively.

After replica 1 becomes the leader in Logs 2 and 4, replica 1 sends WRITE first in 62.5% of complete orders in both logs.

**The first-WRITE advantage follows the leader rather than a permanently privileged replica.**

Supporting line-level examples:

- Log 1: replica 0 receives its own leader PROPOSE at line 84 and sends WRITE at line 87.
- Log 3: replica 0 receives PROPOSE at line 84 and sends WRITE at line 96.
- Log 2: replica 1 proposes CID 1 at line 332 and sends WRITE at line 336.
- Log 4: replica 1 is the proposer of CID 1 at line 341 and CID 2 at line 470.

The full statistical evidence, including every contributing CID and send line, is available in the Question 2 CSV.

## **2.3 WRITE last-sender statistics**

### **Percentage of complete orders in which each replica sends WRITE last**

Replica 0

Replica 1

Replica 2

Replica 3

**Log 1**

6.1%

31.4%

31.5%

30.9%

**Log 2**

31.3%

5.0%

33.4%

30.2%

**Log 3**

7.3%

30.4%

31.2%

31.1%

**Log 4**

31.5%

5.9%

32.1%

30.4%

| Log | Replica 0 | Replica 1 | Replica 2 | Replica 3 |
| --- | --------- | --------- | --------- | --------- |
| 1   | 61        | 313       | **314**   | 308       |
| 2   | 313       | 50        | **334**   | 302       |
| 3   | 73        | 304       | **312**   | 311       |
| 4   | 315       | 59        | **321**   | 304       |

Replica 2 has the largest last-WRITE count in every log.

However, the difference between replica 2 and the other non-leader replicas is relatively small. For example, in Log 3, replica 2 is last 312 times, compared with replica 3 at 311 times.

**Conclusion:** replica 2 has a slight tendency to appear last in the recorded WRITE ordering, but the evidence is not strong enough to establish that replica 2 is systematically slower.

The more pronounced difference is between leaders and non-leaders:

| Log | Leader | Leader first | Leader last |
| --- | ------ | ------------ | ----------- |
| 1   | 0      | 71.2%        | 6.1%        |
| 2   | 1      | 62.5%        | 5.0%        |
| 3   | 0      | 61.8%        | 7.3%        |
| 4   | 1      | 62.5%        | 5.9%        |

## **2.4 ACCEPT first and last statistics**

### **ACCEPT ordering comparison**

First senderLast sender

Replica 0

Replica 1

Replica 2

Replica 3

**Log 2**

24.2%

20.4%

25.9%

29.4%

**Log 3**

20.3%

27.9%

26.3%

25.5%

**Log 4**

26.9%

21.9%

26.3%

24.8%

Logs 2–4 shown for comparison. Full four-log statistics are included in the downloadable plot and statistics CSV.

### **First ACCEPT sender**

| Log | Replica 0 | Replica 1 | Replica 2 | Replica 3 |
| --- | --------- | --------- | --------- | --------- |
| 2   | 242       | 204       | 259       | **294**   |
| 3   | 203       | **279**   | 263       | 255       |
| 4   | **269**   | 219       | 263       | 248       |

### **Last ACCEPT sender**

| Log | Replica 0 | Replica 1 | Replica 2 | Replica 3 |
| --- | --------- | --------- | --------- | --------- |
| 2   | **269**   | 216       | 260       | 254       |
| 3   | 247       | 228       | **263**   | 262       |
| 4   | **259**   | 250       | 240       | 250       |

The ACCEPT ordering does not exhibit the same strong leader advantage observed during WRITE.

For example, replica 1 is the leader in Logs 2 and 4, yet it has the lowest first-ACCEPT count in both logs.

### **Hypothesis**

The WRITE phase is directly influenced by receiving and processing the leader's PROPOSE. The ACCEPT phase additionally depends on when each replica processes enough matching WRITE messages to reach a quorum.

This provides a plausible explanation for the change in ordering between the two phases.

Evidence from Log 1, CID 0:

- Replica 0 reaches WRITE quorum at line 113 and logs ACCEPT at line 114.
- Replica 2 reaches WRITE quorum at line 125 and logs ACCEPT at line 127.
- Replica 1 reaches WRITE quorum at line 132 and logs ACCEPT at line 133.
- Replica 3 reaches WRITE quorum at line 144 and logs ACCEPT at line 145.

Replica 2 sends WRITE last at line 107 but reaches the ACCEPT phase second at line 127.

This is direct evidence that being the last WRITE sender does not imply being the last ACCEPT sender.

### **Files for Question 2**

Per-CID WRITE and ACCEPT ordering CSV · First/last statistics CSV · Send-order comparison plot

# **3. View-based analysis and vote reception ordering**

## **3.1 Identified protocol views**

Using your definition of a view as `(regency, leader, epoch timestamp)`, the following combinations are observed.

| Log | Regency     | Leader     | Epoch        | CIDs                    |
| --- | ----------- | ---------- | ------------ | ----------------------- |
| 1   | 0           | 0          | 0            | 0–999                   |
| 2   | 0           | 0          | 0            | 0, unsuccessful attempt |
| 2   | 1           | 1          | 1            | 0, recovery             |
| 2   | 1           | 1          | 0            | 1–999                   |
| 3   | 0           | 0          | 0            | 0–999                   |
| 4   | 0           | 0          | 0            | 0, unsuccessful attempt |
| 4   | 1           | 1          | 1            | 0, recovery             |
| 4   | 1           | 1          | 0            | 1–999                   |
| 4   | 2 attempted | 2 expected | Not observed | None                    |

The regency assignments for the ordinary consensus entries are inferred from the observed leader and the surrounding leader-change evidence.

### **Important distinction**

The recovery epoch does not become the epoch timestamp of every subsequent CID.

For example, in Log 2:

- Line 221: recovery WRITE for CID 0, timestamp 1.
- Line 301: first recorded decision for the recovered CID 0.
- Line 332: PROPOSE for CID 1 from replica 1.
- Line 333: CID 1 executes PROPOSE at epoch timestamp 0.

Thus, CID 0 is recovered in view `(1,1,1)`, while CID 1 begins in view `(1,1,0)`.

Regency and epoch timestamp are separate protocol concepts.

## **3.2 Which views exhibit similar patterns?**

### **Grouping of observed consensus patterns**

**Logs 1 and 3**

Normal operating view

# **(0, 0, 0)**

Leader 0

**Logs 2 and 4**

Normal operation after recovery

# **(1, 1, 0)**

Leader 1

**Shared pattern**\
Leader usually sends WRITE first; non-leaders have similar last-WRITE distributions; ACCEPT ordering is more balanced.

**Recovery view — Logs 2 and 4**

# **(1, 1, 1)**

Only CID 0 is recovered at timestamp 1.

The most frequently observed complete WRITE send sequences are:

| Log | Most frequent WRITE order | Occurrences |
| --- | ------------------------- | ----------- |
| 1   | 0 → 1 → 3 → 2             | 128         |
| 2   | 1 → 0 → 3 → 2             | 106         |
| 2   | 1 → 3 → 2 → 0             | 106         |
| 2   | 1 → 3 → 0 → 2             | 106         |
| 3   | 0 → 3 → 1 → 2             | 126         |
| 4   | 1 → 2 → 0 → 3             | 115         |

The exact ordering of the non-leaders varies, but the dominant first position changes with the leader.

These frequencies are derived from the complete send sequences and associated line numbers in `q2_send_order.csv`.

## **3.3 Merged WRITE reception order**

For the reception analysis, the first recorded appearance of each distinct sender is used.

This is necessary because several replicas can receive the same message, producing duplicate sender identities in the merged logs.

The following table includes complete four-sender reception sequences in the principal operating view.

| Log | R0 first | R1 first | R2 first | R3 first | Sample |
| --- | -------- | -------- | -------- | -------- | ------ |
| 1   | **579**  | 112      | 134      | 129      | 954    |
| 2   | 146      | **480**  | 140      | 164      | 930    |
| 3   | **472**  | 129      | 152      | 165      | 918    |
| 4   | 152      | **508**  | 147      | 134      | 941    |

The leader is also the most frequently first-observed WRITE sender in the merged reception records.

### **Last-observed WRITE sender**

| Log | R0 last | R1 last | R2 last | R3 last |
| --- | ------- | ------- | ------- | ------- |
| 1   | 66      | **300** | 291     | 297     |
| 2   | 284     | 75      | **310** | 261     |
| 3   | 90      | 284     | **299** | 245     |
| 4   | 271     | 69      | 292     | **309** |

Unlike first position, last position is not consistently associated with one replica.

## **3.4 Merged ACCEPT reception order**

| Log | R0 first | R1 first | R2 first | R3 first | Complete orders |
| --- | -------- | -------- | -------- | -------- | --------------- |
| 1   | —        | —        | —        | —        | 566             |
| 2   | 112      | **180**  | 100      | 115      | 507             |
| 3   | **166**  | 116      | 106      | 125      | 513             |
| 4   | 127      | **208**  | 113      | 98       | 546             |

Log 1's detailed counts are included in the statistics CSV rather than reproduced here.

The leader remains prominent in first-observed ACCEPT reception, although it does not necessarily dominate first-ACCEPT sending.

The smaller sample sizes arise because not every CID contains a processed ACCEPT reception from all four senders. A decision requires only three matching ACCEPT votes.

Therefore, an absent fourth processed vote is not by itself evidence of a faulty replica.

## **3.5 Individual receiver analysis in Log 1**

Log 1 is the only log that permits direct per-receiver vote analysis using the `[replicaN]` prefixes.

For CID 0:

| Receiving replica | Recorded WRITE receive order | Evidence      |
| ----------------- | ---------------------------- | ------------- |
| 0                 | 1 → 3 → 2                    | 109, 112, 149 |
| 1                 | 0 → 3                        | 126, 131      |
| 2                 | 0 → 1 → 3                    | 120, 124, 157 |
| 3                 | 0 → 1 → 2                    | 138, 143, 172 |

The local WRITE vote is counted separately, so the incoming-message order need not contain the receiving replica's own ID.

Across the 4,000 receiver/CID combinations in Log 1, the recorded first incoming WRITE sender distribution is:

### **Log 1 — first incoming WRITE sender**

Replica 0

**1972**

49.3%

Replica 1

**620**

15.5%

Replica 2

**697**

17.4%

Replica 3

**711**

17.8%

Replica 0 accounts for 49.3% of first incoming WRITE observations.

This is noteworthy because replica 0 is also one of the receivers and does not receive its own WRITE through the same incoming-message logging mechanism.

The result supports the hypothesis that leader-associated WRITE ordering is visible at individual receivers, not merely in the merged file.

### **Limitation for Logs 2–4**

A line such as:

`WRITE received from:0, for consensus cId:0`

identifies the sender but not the receiver.

Assigning that line to a particular receiver simply because a nearby line contains `I am:2` would be unreliable: messages from multiple threads and replicas are interleaved.

Accordingly, I have not reconstructed exact individual receiver sequences for Logs 2–4.

### **Files for Question 3**

View and reception-order CSV · Individual receiver ordering for Log 1 · Reception-order plot

# **4. Timeout and leader-change analysis**

## **4.1 Comparison**

### **Timeout-related activity**

Timeout records and forwarding events

Log 1

0 / 0

Log 2

6 / 4

Log 3

0 / 0

Log 4

7 / 4

Timeout

Forwarding

## **188**

STOP retransmission records in Log 4; none in the other three logs.

| Event                | Log 1 | Log 2 | Log 3 | Log 4 |
| -------------------- | ----- | ----- | ----- | ----- |
| Request timeout      | 0     | 6     | 0     | 7     |
| Forward request      | 0     | 4     | 0     | 4     |
| Initial STOP sends   | 0     | 4     | 0     | 5     |
| STOPDATA sends       | 0     | 3     | 0     | 3     |
| SYNC sends           | 0     | 1     | 0     | 1     |
| STOP retransmissions | 0     | 0     | 0     | 188   |

All timeout counts are counts of logged timeout events, not counts of distinct timed-out client requests.

## **4.2 Log 1 and Log 3**

Neither log contains a recorded timeout, STOP, STOPDATA, SYNC or leader-change event.

These logs represent the normal execution baseline.

The absence of timeout events is established by the complete-file scan in `analyze.py`, rather than by examining only a selected consensus instance.

## **4.3 Log 2 — Successful recovery of CID 0**

### **Recovery sequence in Log 2**

1. **CID 0 begins at timestamp 0**

   Lines 76–124

   Leader 0 proposes; all four replicas log WRITE sends.
2. **Only two ACCEPT sends**

   Lines 104–115, 147–148

   Replicas 0 and 1 enter ACCEPT. Observed ACCEPT counts reach two, not three.
3. **Request timeout and forwarding**

   Lines 163–170

   Four timeout records are followed by forwarding to the leader.
4. **Leader change starts**

   Lines 171–195

   Further timeouts initiate STOP activity involving all four replicas.
5. **STOPDATA and SYNC**

   Lines 197–223

   Replica 1 is identified as the sender of SYNC.
6. **CID 0 resumes at timestamp 1**

   Lines 221, 226, 236, 258

   Four recovery WRITE messages appear.
7. **Four local decisions**

   Lines 301, 306, 307, 322

   ACCEPT quorum is reached and CID 0 completes.
8. **Execution and client reply**

   Lines 324–330

   Four execution records and one returned value are observed.

### **Why did the initial attempt stall?**

**Evidence:**

- All four replicas send WRITE: lines 84, 87, 100 and 124.
- Only two replicas log ACCEPT sends: replica 0 at line 105 and replica 1 at line 115.
- No epoch-0 ACCEPT quorum of three is recorded.
- Eleven out-of-context messages occur during the initial attempt: lines 73, 74, 95, 101, 122, 129, 131, 132, 133, 144 and 149.
- Two additional readiness announcements appear at lines 150–162, after consensus processing has already begun.

**Hypothesis:** consensus processing may have begun before all replicas had completed initialization. This could have contributed to messages being handled out of context and to insufficient ACCEPT participation.

The log establishes the stall and incomplete ACCEPT phase. It does not conclusively establish the underlying implementation or scheduling cause.

## **4.4 Log 4 — Recovery plus an additional unsuccessful leader change**

The initial behaviour of Log 4 closely resembles Log 2.

| Event                         | Evidence in Log 4  |
| ----------------------------- | ------------------ |
| Four initial WRITE sends      | 84, 91, 94, 105    |
| Two initial ACCEPT sends      | 102, 116           |
| Four timeout/forward pairs    | 163–170            |
| Leader-change attempts        | 171–176            |
| Four STOP sends for regency 1 | 173, 176, 187, 188 |
| Additional timeout            | 195                |
| Attempt to start regency 2    | 196, 201           |
| SYNC for regency 1            | 222                |
| Recovery WRITE messages       | 230, 235, 245, 265 |
| Four recovered decisions      | 308, 312, 319, 333 |
| Client returned value         | 339                |

The distinguishing event occurs at lines 195–201:

```
195 -- The following requests timed out: [...]
196 -- Attempting to start leader change for requests [...]
...
201 -- Sending STOP message to install regency 2 ...
```

Regency 2 is attempted before CID 0 has completed recovery under regency 1.

Despite this additional attempt, replica 1 proceeds with SYNC for regency 1 at line 222, allowing consensus to recover.

### **Files for Question 4**

All timeout and recovery events with raw text and line numbers · Timeout and recovery plot

# **5. Analysis of the ordering and relationship between events**

## **5.1 Normal consensus chain**

The normal chain described in the question is consistent with the observed logs.

Client reply

## **5.2 Direct evidence from Log 1**

Replica 0, CID 0:

| Stage                               | Line           | Event                                   |
| ----------------------------------- | -------------- | --------------------------------------- |
| PROPOSE                             | 84             | PROPOSE received from replica 0         |
| Execute proposal                    | 85             | Epoch timestamp 0                       |
| WRITE                               | 87             | Replica 0 sends WRITE                   |
| Local WRITE vote                    | 88             | One WRITE                               |
| Second WRITE                        | 109–110        | Two WRITEs                              |
| Third WRITE                         | 112–113        | Three WRITEs                            |
| ACCEPT                              | 114            | Replica 0 sends ACCEPT                  |
| Actual speculative ACCEPT broadcast | 147            | Written value matches                   |
| ACCEPT processing                   | 152–153        | One ACCEPT                              |
| Later local decision                | 185–208 region | Decision records for remaining replicas |

A particularly clear local chain is replica 2:

| Stage                        | Line |
| ---------------------------- | ---- |
| PROPOSE received             | 96   |
| WRITE sent                   | 107  |
| WRITE quorum reached         | 125  |
| ACCEPT send marker           | 127  |
| Speculative ACCEPT broadcast | 155  |
| ACCEPT quorum reached        | 167  |
| Local decision               | 168  |

The local decision at line 168 occurs immediately after a logged ACCEPT quorum of three at line 167.

This provides direct, replica-attributed evidence of the relationship between quorum formation and decision.

## **5.3 Full local-chain validation in Log 1**

The automated analysis examines each CID and receiver combination independently.

Complete observable local chains

# **3,660**

91.5% of 4,000 combinations

Incomplete textual chains

# **340**

8.5% of combinations

Detected local ordering inversions

# **0**

Among parsed stages, using their first observed line positions.

A complete local chain in this check requires an observable PROPOSE, WRITE, WRITE quorum, ACCEPT send marker, ACCEPT quorum, decision and execution. It excludes the client reply and speculative broadcast from the completeness test.

The result supports the expected ordering at the individual replica level in Log 1. The 340 incomplete chains cannot be declared protocol failures because of the damaged log content.

Every receiver/CID combination and the corresponding event lines are available in `local_chain_log1.csv`.

## **5.4 Normal chain comparison across all logs**

| Log | WRITE quorum records | ACCEPT send records | ACCEPT quorum records | Decisions |
| --- | -------------------- | ------------------- | --------------------- | --------- |
| 1   | 3,989                | 3,991               | 3,991                 | 3,995     |
| 2   | 4,002                | 4,002               | 4,000                 | 4,000     |
| 3   | 4,000                | 4,000               | 4,000                 | 4,000     |
| 4   | 4,002                | 4,002               | 4,000                 | 4,000     |

Quorum records here mean explicitly logged vote counts equal to three, not every record whose count exceeds three.

### **Interpretation**

Log 3 displays exact equality across the principal stages. Every CID has four observed WRITE quorums, four ACCEPT sends, four ACCEPT quorums and four decisions.

Logs 2 and 4 contain two additional WRITE quorum and ACCEPT send records, attributable to the initial failed attempt for CID 0.

Neither unsuccessful attempt reaches an ACCEPT quorum.

## **5.5 Recovery branch**

The recovery path supplements the normal chain; it does not replace it.

Observed in Logs 2 and 4. This diagram represents logical protocol ordering, not elapsed time.

### **Evidence of the same CID restarting**

| Stage                         | Log 2 | Log 4 |
| ----------------------------- | ----- | ----- |
| Initial epoch 0               | 77–98 | 76–89 |
| First timeout                 | 163   | 163   |
| First STOP                    | 173   | 173   |
| First STOPDATA send           | 197   | 197   |
| SYNC send                     | 213   | 222   |
| First recovery WRITE, epoch 1 | 221   | 230   |
| First recovered WRITE quorum  | 245   | 252   |
| First recovered ACCEPT send   | 246   | 253   |
| First recovered ACCEPT quorum | 300   | 306   |
| First recovered decision      | 301   | 308   |
| Client reply                  | 330   | 339   |

The logs directly support the interpretation that a timeout does not necessarily cause a CID to be abandoned. Instead, recovery allows the same CID to complete at a higher epoch timestamp.

## **5.6 Global ordering versus local ordering**

One must not require all replicas to finish a phase before any replica enters the next phase.

For example, in Log 2:

- Replica 0 reaches WRITE quorum at line 104.
- Replica 0 logs its ACCEPT send at line 105.
- Replica 2 logs its WRITE send at line 124.

Therefore, an ACCEPT event can appear before the last WRITE send in the merged log without violating the normal protocol chain.

Likewise, in Log 2, CID 999's client returned-value line is 128202, while further replica decisions appear at lines 128216 and 128225.

A client reply does not imply that every replica must already have logged its local decision and execution.

These examples show why a global sequence of all messages must not be confused with the local causal sequence at each replica.

### **Files for Question 5**

Per-CID core-chain event counts and line numbers · Individual local-chain validation, Log 1 · Core-chain comparison plot

# **6. Detailed regency analysis**

## **6.1 Number of installed and attempted regencies**

### **Regency progression by log**

Log 1

Regency 0

Installed

Log 2

Regency 0

Installed

Regency 1

Installed

Log 3

Regency 0

Installed

Log 4

Regency 0

Installed

Regency 1

Installed

Regency 2

Attempted

| Log | Installed, including initial | Subsequent successful changes | Uninstalled attempts |
| --- | ---------------------------- | ----------------------------- | -------------------- |
| 1   | 1                            | 0                             | 0                    |
| 2   | 2                            | 1                             | 0                    |
| 3   | 1                            | 0                             | 0                    |
| 4   | 2                            | 1                             | 1                    |

There are no regency events in Logs 1 and 3. Regency 0 is their inferred initial operating regency.

## **6.2 Log 1**

Regency 0 operates under replica 0.

Evidence:

- CID 0 PROPOSE messages from replica 0: lines 84, 90, 94 and 96.
- CID 0 reaches WRITE and ACCEPT quorums: lines 113–168.
- CID 999 completes: lines 127928–127965.
- The full-file scan finds no timeout or regency-change messages.

There is no observed leader replacement.

The first-WRITE statistics indicate that replica 0 differs from the other replicas primarily through its role as leader.

## **6.3 Log 2 — Regency 1 installation**

### **STOP send and receive evidence**

| Replica | First observed STOP reception identifying sender | Inferred role                      |
| ------- | ------------------------------------------------ | ---------------------------------- |
| 0       | 177                                              | Initial initiator                  |
| 3       | 183                                              | Initial initiator                  |
| 1       | 188                                              | Joined subsequent to initial STOPs |
| 2       | 195                                              | Joined subsequent to initial STOPs |

The four anonymous STOP sending lines appear at 173, 176, 185 and 190.

Because those lines have no sender IDs, the initiator identities are inferred from the order of the following received STOP messages.

The likely interpretation is that replicas 0 and 3 initiate the leader change after request timeouts, while replicas 1 and 2 join after receiving STOP messages.

The exact mapping of each anonymous sending line to a replica cannot be established conclusively.

### **Threshold analysis**

- Distinct STOP senders: **4**.
- Recorded STOP receptions: **12**.
- F+1 join threshold: **2**.
- First two distinct STOP senders are visible by line 183.
- All four distinct STOP senders are visible by line 195.

The global evidence exceeds the F+1 threshold. Since individual receivers are unidentified, the precise line at which each replica reaches its own join threshold cannot be proven.

### **Leader installation evidence**

Log 2 contains:

- `Last regency: 1, next regency: 1` at line 196.
- STOPDATA from replica 3 at line 201.
- STOPDATA from replica 0 at line 211.
- SYNC sending at line 213.
- SYNC received from replica 1 at lines 215, 217 and 219.
- STOPDATA from replica 2 at line 222.
- Subsequent CID 1 PROPOSE from replica 1 at line 332.

These observations support replica 1 being installed as the new leader.

This matches the background hypothesis:

\\[ \text{leader}=\text{regency}\bmod N \\]

\\[ 1\bmod4=1 \\]

Replica 0 continues participating in consensus as a non-leader. Its recovery ACCEPT send at line 246 demonstrates continued voting activity.

There is no evidence in the observed subsequent PROPOSE entries that replica 0 continues acting as the leader.

## **6.4 Log 3**

Log 3 remains in regency 0 under replica 0.

Evidence:

- PROPOSE from replica 0: lines 84, 88, 90 and 93.
- Complete normal CID 0 execution: lines 95–211.
- CID 1 PROPOSE from replica 0: lines 213–225.
- Final decisions and executions: lines 128100–128126.

No regency changes, failed regencies or attempted leader replacements are observed.

## **6.5 Log 4 — Regency 1 installation**

The STOP participation pattern resembles Log 2.

| Replica | First STOP reception identifying sender | Inferred role          |
| ------- | --------------------------------------- | ---------------------- |
| 0       | 177                                     | Initial initiator      |
| 3       | 183                                     | Initial initiator      |
| 1       | 191                                     | Subsequent participant |
| 2       | 202                                     | Subsequent participant |

Anonymous STOP sends for regency 1 occur at lines 173, 176, 187 and 188.

As in Log 2, the probable initiating replicas are 0 and 3. Replicas 1 and 2 probably join after the initial STOP messages.

This is an inference, not a confirmed sender attribution.

The four distinct STOP senders and twelve recorded STOP receptions support successful participation in the leader change.

Replica 1 sends SYNC, as evidenced by lines 222, 224, 226 and 228.

Recovery proceeds successfully, and replica 1 is the subsequent proposer at lines 341, 470 and 599.

## **6.6 Log 4 — Regency 2 failure to install**

This is the most unusual regency behaviour among the four logs.

### **Evidence first**

| Observation                            | Evidence               |
| -------------------------------------- | ---------------------- |
| Additional timeout                     | 195                    |
| Attempt to start leader change         | 196                    |
| STOP send for regency 2                | 201                    |
| First STOP received from replica 1     | 210                    |
| Other replicas report 1/1 regency pair | 211, 215, 221          |
| Some records report 1/2 regency pair   | 203, 205, 213, 232     |
| Later repeated STOP receptions         | 7369, 7372, 7386       |
| Continued repeated STOPs               | 16266, 16278, 16280    |
| Final retransmission examples          | 129648, 129655, 129662 |
| Final received STOPs from replica 1    | 129663, 129665, 129667 |
| Final recorded 1/1 pair                | 129668                 |

The complete scan identifies:

- One distinct STOP sender for regency 2: replica 1.
- 567 recorded STOP receptions for regency 2.
- 188 explicit STOP retransmission records.
- No SYNC send for regency 2.
- No observed installation of regency 2.
- No observed replacement of leader 1 with leader 2.

The 567 STOP receptions correspond numerically to three receptions for each of the 189 initial/retransmitted STOP send events.

\\[ 189\times3=567 \\]

This numerical consistency supports repeated dissemination of STOP messages to the three other replicas. It does not independently establish their individual receiver identities.

### **Was the join threshold reached?**

### **Distinct STOP senders by attempted regency**

Dashed line: F+1 join threshold of two distinct replicas. R1 and R2 denote regencies 1 and 2.

For regency 2:

\\[ |\text{observed distinct STOP senders}|=1 \\]

\\[ F+1=2 \\]

The observed STOP participation does not reach the join threshold.

Repeated STOP receptions from the same sender do not increase the number of distinct participating replicas.

### **Hypothesis**

Replica 1 appears to have initiated an additional leader-change attempt while CID 0 was still undergoing recovery in regency 1.

The other replicas did not exhibit sufficient distinct STOP participation to advance to regency 2. Consequently, the attempted change remained pending while normal consensus operation continued under regency 1.

This interpretation is supported by the repeated pairs:

```
Last regency: 1, next regency: 1
```

However, the logs do not establish whether the persistent retransmission is an implementation defect, a timer-cancellation problem or another protocol-state management issue.

That would require additional instrumentation or inspection of the relevant BFT-SMaRt implementation.

## **6.7 Did the uninstalled regency affect later decisions?**

**No decision failure attributable to regency 2 is observed.**

Evidence:

- CID 0 completes its recovered decision sequence at lines 308–333.
- CID 1 is proposed by replica 1 at line 341.
- CID 2 is proposed by replica 1 at line 470.
- CID 999 reaches all four recorded decisions at lines 128385, 128389, 128402 and 128410.
- Application execution and client reply reach value 1000 at lines 128401–128414.
- Regency-2 STOP retransmissions continue at lines 129648–129668.

Thus, the additional STOP activity persists even after the final recorded client operation has completed.

There may have been additional communication or processing overhead, but its impact on execution latency or throughput cannot be measured without wall-clock timestamps.

## **6.8 Which replicas behave differently during leader changes?**

| Replica | Observed or inferred behaviour                                      |
| ------- | ------------------------------------------------------------------- |
| 0       | Initial leader; probable initial STOP initiator in Logs 2 and 4     |
| 1       | Installed replacement leader; only observed regency-2 STOP sender   |
| 2       | Last distinct regency-1 STOP sender to appear in both recovery logs |
| 3       | Probable second initial STOP initiator in both recovery logs        |

Replica 2 is the last distinct STOP sender observed for regency 1:

- Log 2: line 195.
- Log 4: line 202.

This resembles its slight tendency to appear last in WRITE send ordering.

However, the evidence establishes only later appearance in recorded line order. It does not establish slower network transmission, delayed wall-clock response or faulty behaviour.

Replica 1 exhibits the clearest qualitatively different behaviour in Log 4 because it alone is identified as sending STOP messages for the uninstalled regency 2.

### **Files for Question 6**

Regency analysis CSV with STOP sender identities and evidence lines · Regency participation plot

# **7. Warnings, unusual messages and parsing limitations**

## **7.1 Out-of-context messages**

### **Observed out-of-context messages**

Log 1

4,511

Log 2

4,881

Log 3

4,818

Log 4

4,773

Out-of-context messages occur in both normal and recovery logs.

Examples:

| Log | Example lines             |
| --- | ------------------------- |
| 1   | 193, 194, 195, 209        |
| 2   | 73, 74, 95, 101, 122, 129 |
| 3   | 197, 198, 205, 207        |
| 4   | 73, 77, 119, 120, 121     |

Their presence alone is therefore not sufficient to identify a failed consensus instance.

The more important combination in Logs 2 and 4 is that multiple out-of-context messages occur during CID 0, the ACCEPT phase remains incomplete, and request timeouts subsequently appear.

The parser did not detect conventional warning, error or exception keywords in the four logs. This does not mean that there are no unusual protocol conditions.

## **7.2 Speculative ACCEPT messages**

The messages concerning the creation of cryptographic proof for speculative ACCEPTs must be distinguished from actual ACCEPT transmission.

For example, in Log 1:

- Line 99: speculative ACCEPT proof creation.
- Line 113: WRITE quorum reached.
- Line 114: `Sending ACCEPT message` marker.
- Line 147: speculative ACCEPT value confirmed and sent.

The primary send-order statistics use line 114's type of marker because it explicitly identifies the replica.

This means the analysis measures entry into the logged ACCEPT-send phase, not necessarily the precise order of actual network transmission.

This distinction is particularly important in Logs 2–4 because speculative ACCEPT broadcast lines have no replica prefix.

## **7.3 Spliced and damaged lines**

Two separate parsing audit files were generated.

The first identifies recognizable client/server output concatenations.

| Log | Detected spliced lines |
| --- | ---------------------- |
| 1   | 7                      |
| 2   | 1,212                  |
| 3   | 1,237                  |
| 4   | 1,275                  |

A broader parsing audit also includes damaged prefixes, unexpected formats and potentially concatenated numeric values. It deliberately over-includes suspicious lines, so its entries must not be interpreted as a count of completely unreadable lines.

Examples of damaged lines in Log 1:

| Line | Original text or fragment                                   |
| ---- | ----------------------------------------------------------- |
| 449  | `, returned value: 3f context msg with id 2`                |
| 465  | `replica0] -- Out of context msg with id 2`                 |
| 585  | `, returned value: 4ter was incremented. Current value = 4` |
| 591  | `replica1] -- ACCEPT from 2 for consensus 3`                |
| 592  | `Invocation 4- Out of context msg with id 3`                |
| 700  | `, returned value: 5ssing paxos msg with id 4`              |
| 852  | `er was incremented. Current value = 6`                     |
| 978  | `, returned value: 7ter was incremented. Current value = 7` |
| 1106 | `replica2] (8) Counter was incremented. Current value = 8`  |
| 1111 | `Invocation 88) Counter was incremented. Current value = 8` |

Some of these lines retain enough information to extract an event or value. Others lack the beginning of the message or the full replica prefix.

I have not invented missing characters or assigned unknown receiver identities to those events.

**Parsing audit downloads:**

Detected client/server splices · Broader audit of suspicious and damaged lines

# **8. Overall research conclusions**

| Research question                                   | Finding                                                                                              | Confidence                 |
| --------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | -------------------------- |
| Did all logs make consensus progress?               | All reach CID 999, with decisions observed for all 1,000 CIDs.                                       | High                       |
| Does the leader influence WRITE order?              | Current leader dominates first-WRITE ordering.                                                       | High                       |
| Is one replica consistently slow?                   | Replica 2 has a slight last-WRITE tendency, but the evidence does not establish persistent slowness. | Limited                    |
| Does ACCEPT order follow WRITE order?               | No. ACCEPT order is more balanced and can differ substantially.                                      | High                       |
| Are similar views associated with similar patterns? | Logs 1/3 and Logs 2/4 exhibit corresponding leader-dependent patterns.                               | High                       |
| Did timeouts prevent eventual decisions?            | No. Both affected logs recover CID 0.                                                                | High                       |
| Was regency 2 installed?                            | No installation is observed in Log 4.                                                                | High                       |
| Did regency 2 reach the join threshold?             | Only one distinct STOP sender is observed.                                                           | High for recorded evidence |
| Did regency 2 prevent later decisions?              | All later CIDs reach decisions despite continued STOP retransmission.                                | High                       |
| Did recovery increase latency?                      | Cannot be measured from these logs.                                                                  | Not determinable           |
| Can exact initiator identities be established?      | Initial initiators 0 and 3 are inferred, not conclusively identified.                                | Limited                    |

The strongest research result is that **the leader's identity has a measurable relationship with WRITE ordering, whereas ACCEPT ordering is less dependent on the leader and more consistent with quorum formation across replicas.**

The second major result is the distinction between successful consensus recovery and unsuccessful regency advancement. Log 4 demonstrates that an uninstalled regency attempt can coexist with continuing consensus progress in the previously installed regency.

# **9. Generated files**

All files are included in the complete ZIP package.

## **Python scripts**

| File        | Description                                                                     |
| ----------- | ------------------------------------------------------------------------------- |
| analyze.py  | Main log parser, CID/epoch grouping, event extraction, statistics and six plots |
| audit.py    | Parsing audit, frequent ordering patterns and individual local-chain validation |
| results.txt | Raw statistical output from the main analysis script                            |

## **CSV files**

| Question | CSV                        | Contents                                                                          |
| -------- | -------------------------- | --------------------------------------------------------------------------------- |
| 1        | q1_events.csv              | Parsed events, original line numbers, CID, epoch, sender, receiver and vote count |
| 1        | q1_summary.csv             | Aggregate measurements for each log                                               |
| 2        | q2_send_order.csv          | Per-CID send orders, first/last replicas and evidence lines                       |
| 3        | q3_views_receive_order.csv | View identifiers and merged receive orders                                        |
| 4        | q4_recovery.csv            | Timeout, forwarding, STOP, STOPDATA, SYNC and related messages                    |
| 5        | q5_chain.csv               | Per-attempt protocol-chain counts and line references                             |
| 6        | q6_regencies.csv           | Regency status, expected leaders, STOP participation and installation evidence    |

Additional CSVs:

| File                   | Contents                                                                |
| ---------------------- | ----------------------------------------------------------------------- |
| order_statistics.csv   | First/last statistics grouped by log, regency, epoch, phase and replica |
| local_receive_log1.csv | Individual receiver vote ordering in Log 1                              |
| local_chain_log1.csv   | Local ordering validation for each CID and replica                      |
| spliced_lines.csv      | Detected output concatenations                                          |
| parse_audit.csv        | Broader parsing audit with original suspicious text                     |

## **Six generated plots**

**Figure 1. Consensus activity comparison**

PROPOSE, WRITE, ACCEPT, decision, execution and reply counts

Open PNG&#x20;

**Figure 2. WRITE and ACCEPT sending order**

First and last positions for each replica

Open PNG&#x20;

**Figure 3. Vote reception ordering**

Merged first and last received sender statistics

Open PNG&#x20;

**Figure 4. Timeout and recovery activity**

Timeouts, forwarding and STOP retransmissions

Open PNG&#x20;

**Figure 5. Core consensus chain**

Comparison of quorum formation and decision records

Open PNG&#x20;

**Figure 6. Regency participation**

Distinct STOP senders and F+1 threshold

Open PNG&#x20;

Direct plot downloads: Figure 1 · Figure 2 · Figure 3 · Figure 4 · Figure 5 · Figure 6.

## **Reproducing the analysis**

Extract the ZIP package so that the `analysis` directory is located alongside the four original log files.

Install the required Python packages:

```
pip install pandas matplotlib
```

Run:

```
python analysis/analyze.py
python analysis/audit.py
```

The scripts regenerate the datasets and plots.

### **Limitations to retain in a thesis or research report**

The analysis is descriptive rather than a formal statistical significance test. Replica ordering is measured using recorded line positions, not actual transmission or reception times. Some event identities and regency assignments are inferred, recovery WRITE sends cannot be individually attributed in Logs 2 and 4, and exact per-receiver causal validation is possible only in Log 1. The broader parsing audit flags suspicious lines rather than exhaustively reconstructing or classifying every damaged fragment.

These limitations should be retained when presenting the results, particularly when discussing replica performance, failure causes, leader-change initiators and the possible performance impact of repeated STOP messages.
