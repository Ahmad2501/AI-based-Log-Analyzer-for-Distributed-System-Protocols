Can you analyze these four HotStuff logs based on measurable protocol events?

Focus on events such as:

- block too old
- Failed to verify sync info
- OnLocalTimeout
- OnRemoteTimeout
- not enough timeouts
- VoteRule: liveness condition failed
- HighQC updates
- HighQC not updated
- view advancement
- commit, DECIDE, and execute events

For each event, compare the counts across the four runs.

Then explain:
- the main differences,
- the main similarities,
- which run or runs behave differently,
- and possible reasons for the differences.

Give concrete evidence from the logs for your conclusions.

I’ll quantify the requested event classes across all four local logs, then compare view progression and commit/decide/execute chains. I’ll also inspect the surrounding sequences for the verification and timeout anomalies so the explanation is tied to concrete log evidence, not just totals.

Ran terminal command: cd <repo> && printf '%s\n' '--- log files ---' && find dataset -maxdepth 2 -type f -name 'main*.log' -printf '%p %s bytes\n' | sort && printf '%s\n' '--- line counts ---' && wc -l dataset/run-00{1,2,3,4}-normal/main*.log

The four logs are present and comparable, with run 002 much shorter than the other three. I’m now using exact log markers for counts, plus per-run view ranges and per-replica distributions, which will separate “the run ended early” from genuine protocol behavior.

Ran terminal command: cd <repo> && for spec in 'run-001-normal/main.log' 'run-002-normal/main_2.log' 'run-003-normal/main_3.log' 'run-004-normal/main_4.log'; do printf '\n=== %s ===\n' "$spec"; awk ' /INFO[[:space:]].*block too old/ {old++} /Failed to verify sync info/ {verify++} /synchronizer/synchronizer.go:183[[:space:]]+OnLocalTimeout$/ {local++} /OnRemoteTimeout/ {remote++} /not enough timeouts/ {notenough++} /VoteRule: liveness condition failed/ {live++} /Successfully updated HighQC/ {highyes++} /HighQC not updated/ {highno++} /Advanced to view/ {advance++} /CommitRule - COMMIT:/ {commit++} /CommitRule - DECIDE:/ {decide++} /consensus/committer.go:89[[:space:]]+EXEC:/ {exec++} END {printf "lines=%d\nblock_too_old=%d\nfailed_verify_sync=%d\nOnLocalTimeout=%d\nOnRemoteTimeout=%d\nnot_enough_timeouts=%d\nliveness_failed=%d\nHighQC_updated=%d\nHighQC_not_updated=%d\nview_advanced=%d\ncommit=%d\ndecide=%d\nexecute=%d\n", NR,old,verify,local,remote,notenough,live,highyes,highno,advance,commit,decide,exec}' "dataset/$spec"; done

Ran terminal command: cd <repo> && for spec in 'run-001-normal/main.log' 'run-002-normal/main_2.log' 'run-003-normal/main_3.log' 'run-004-normal/main_4.log'; do printf '\n=== %s view/replica summary ===\n' "spec"; awk '/Advanced to view/ {v= NF+0; if(v>max)max=v; if(min==0||v<min)min=v; n[v]++; r[$3]++; rv[$3 SUBSEP v]++} END {printf "advanced_min=%d advanced_max=%d unique_views=%d\n",min,max,length(n); for(i=1;i<=4;i++) printf "replica_hs%d_advances=%d\n",i,r["hs" i]}' "dataset/$spec"; printf '%s\n' '--- last protocol markers ---'; rg 'Advanced to view|Failed to verify sync info|EXEC:' "dataset/$spec" | tail -5; done

The first comparison shows a strong structural pattern: every replica advances through the same contiguous view range in each run, so the totals are approximately four times the per-replica view count. Run 002 is therefore not merely “more faulty”; it reaches only view 1125 versus roughly 3630–3716 in the other runs, while its verification failures are disproportionately higher. I’m narrowing that down by classifying the failure messages and checking event rates per view.

Ran terminal command: cd <repo> && for spec in 'run-001-normal/main.log' 'run-002-normal/main_2.log' 'run-003-normal/main_3.log' 'run-004-normal/main_4.log'; do printf '\n=== %s failure details ===\n' "$spec"; grep -E 'Failed to verify sync info|Failed to create sync info|overlapping signatures|failed to verify signature' "dataset/$spec" | sed -E 's/^.*(Failed to verify sync info|Failed to create sync info|overlapping signatures|failed to verify signature.*)$/\1/' | sort | uniq -c; done

Ran terminal command: cd <repo> && for spec in 'run-001-normal/main.log' 'run-002-normal/main_2.log' 'run-003-normal/main_3.log' 'run-004-normal/main_4.log'; do printf '\n=== %s normalized rates ===\n' "spec"; awk '/Advanced to view/ {v= NF+0; adv[v]++} /OnRemoteTimeout/ {remote++} /not enough timeouts/ {wait++} /Successfully updated HighQC/ {yes++} /HighQC not updated/ {no++} /CommitRule - COMMIT:/ {commit++} /CommitRule - DECIDE:/ {decide++} /consensus/committer.go:89[[:space:]]+EXEC:/ {exec++} END {printf "max_view=%d advances=%d remote/view=%.3f waits/view=%.3f updated/view=%.3f not_updated/view=%.3f commit/view=%.3f decide/view=%.3f exec/view=%.3f\n", v, (yes+no+0)/1, remote/v, wait/v, yes/v, no/v, commit/v, decide/v, exec/v}' "dataset/$spec"; done

Ran terminal command: cd <repo> && for spec in 'run-001-normal/main.log' 'run-002-normal/main_2.log' 'run-003-normal/main_3.log' 'run-004-normal/main_4.log'; do printf '\n=== %s tail ===\n' "$spec"; tail -n 12 "dataset/$spec"; done

Ran terminal command: cd <repo> && for spec in 'run-001-normal/main.log' 'run-002-normal/main_2.log' 'run-003-normal/main_3.log' 'run-004-normal/main_4.log'; do printf '\n=== %s exact failure lines ===\n' "$spec"; grep -E 'Failed to verify sync info|Failed to create sync info' "dataset/$spec" | sed -E 's/^.*advanceView: (Failed.*)$/\1/' | sort | uniq -c; done

Ran terminal command: cd <repo> && for spec in 'run-001-normal/main.log' 'run-002-normal/main_2.log' 'run-003-normal/main_3.log' 'run-004-normal/main_4.log'; do printf '\n=== %s per-view rates ===\n' "spec"; awk '/Advanced to view/ {v= NF+0} END {max=v} /OnRemoteTimeout/ {remote++} /not enough timeouts/ {wait++} /Successfully updated HighQC/ {yes++} /HighQC not updated/ {no++} /CommitRule - COMMIT:/ {commit++} /CommitRule - DECIDE:/ {decide++} /consensus/committer.go:89[[:space:]]+EXEC:/ {exec++} END {printf "max_view=%d remote=%.3f wait=%.3f updated=%.3f not_updated=%.3f commit=%.3f decide=%.3f exec=%.3f per_view\n", max,remote/max,wait/max,yes/max,no/max,commit/max,decide/max,exec/max}' "dataset/$spec"; done

Ran terminal command: cd <repo> && for spec in 'run-001-normal/main.log' 'run-002-normal/main_2.log' 'run-003-normal/main_3.log' 'run-004-normal/main_4.log'; do printf '\n=== %s evidence lines ===\n' "$spec"; grep -n -m 1 -E 'block too old|Failed to verify sync info|OnLocalTimeout|OnRemoteTimeout|not enough timeouts|VoteRule: liveness condition failed|Successfully updated HighQC|HighQC not updated|Advanced to view|CommitRule - COMMIT|CommitRule - DECIDE|consensus/committer.go:89.*EXEC' "dataset/$spec"; done

The normalized rates make the distinction clearer. Runs 001, 003, and 004 behave almost identically: about 0.41–0.45 remote timeouts per view and 0.17–0.18 “not enough” waits. Run 002 is about 2.6 times higher on both, and it alone has a “quorum certificate: block not found” verification failure. I’m checking the implementation’s event ordering now to explain how these symptoms affect progress and why the commit counts remain close to four per view.

Read , lines 35 to 110

Read , lines 35 to 132

Read , lines 160 to 310

Read , lines 35 to 99

The source confirms the interpretation: OnRemoteTimeout first tries advanceView, then waits for quorum; “not enough timeouts” is the non-quorum branch, while a quorum can trigger a second advance. HighQC not updated is expected for stale QCs, and DECIDE is stricter than COMMIT, requiring the three-chain parent relationships. I’m collecting a few precise log locations and then I’ll synthesize the results with both raw counts and normalized differences.

Ran terminal command: cd <repo> && for spec in 'run-001-normal/main.log' 'run-002-normal/main_2.log' 'run-003-normal/main_3.log' 'run-004-normal/main_4.log'; do printf '\n=== %s ===\n' "spec"; for pat in 'block too old' 'Failed to verify sync info' 'OnLocalTimeout ' 'OnRemoteTimeout $advancing view$' 'not enough timeouts' 'Successfully updated HighQC' 'HighQC not updated' 'Advanced to view' 'CommitRule - COMMIT' 'CommitRule - DECIDE' 'EXEC:'; do line=$(grep -n -m 1 -E "$pat" "dataset/$spec" | cut -d: -f1); printf '%-38s %s\n' "$pat" "${line:-not found}"; done; done

Summary

All four runs use the same four-replica, 10-second configuration and make progress. Runs 001, 003, and 004 are highly similar. Run 002 is the outlier: it advances only 1,125 views and experiences substantially more timeout-related activity per view.

Event	Run 001	Run 002	Run 003	Run 004
block too old	979	402	977	901
Failed sync verification	5	17	10	10
OnLocalTimeout	192	162	206	196
OnRemoteTimeout	1,524	1,203	1,624	1,563
not enough timeouts	621	491	648	643
Liveness failures	4	4	4	4
HighQC updated	14,751	4,448	14,396	14,635
HighQC not updated	12,045	4,089	11,868	11,970
View advancements	14,860	4,496	14,516	14,744
Commit events	14,743	4,434	14,384	14,628
Decide events	14,743	4,408	14,362	14,628
Execute events	14,740	4,432	14,380	14,624
Maximum view	3,716	1,125	3,630	3,687

Main difference

Run 002 has much higher event rates per view:

Rate per view	Run 001	Run 002	Run 003	Run 004
Remote timeouts	0.410	1.069	0.447	0.424
Not enough timeouts	0.167	0.436	0.179	0.174
Failed sync verification	0.001	0.015	0.003	0.003
Block too old	0.264	0.357	0.269	0.244

Run 002 therefore spends considerably more protocol activity handling timeouts and stale synchronization information. This explains why it reaches only about 30% as many views as Run 001 during the same nominal duration.

Run 002 also has a unique failure:

failed to verify quorum certificate: block not found

The other verification failures are timeout-certificate signature failures. Run 002 has 16 timeout-certificate verification failures plus one missing-block failure. See main_2.log:358.

Similarities

All runs report exactly four VoteRule: liveness condition failed events, at startup. This is expected while the first proposal references the genesis/high-QC state. Example: main.log:63.
Every run advances continuously through contiguous views.
Commit, decide, and execute counts are approximately four per view, matching the four replicas.
block too old is common in every run because replicas receive votes for blocks already below their current HighQC. The voting machine explicitly rejects blocks whose view is at or below HighQC.
HighQC not updated is also normal: replicas frequently receive valid but older QCs. The synchronizer logs this when the incoming QC does not exceed the stored HighQC.
All runs end normally when the controller cancels the context, rather than stopping because consensus permanently fails. Example: main_2.log:63922.

Why the counts differ

The implementation explains the pattern:

A local timeout creates and sends a timeout message.
Remote timeouts are accumulated until quorum is reached.
Before quorum, the node logs not enough timeouts.
After quorum, it creates a timeout certificate and advances again.
Invalid sync information is rejected before view advancement.
A valid QC may update HighQC, or may be rejected as stale.
A three-chain is required for DECIDE; therefore decide counts can be slightly lower near the end of a run.

The relevant control flow is in synchronizer.go, especially OnLocalTimeout, OnRemoteTimeout, and advanceView. The three-chain commit/decide behavior is implemented in chainedhotstuff.go.

The strongest conclusion is that Run 002 is not exhibiting a different consensus rule. It exhibits substantially higher timeout and synchronization pressure, including one missing-block condition, which reduces useful view throughput. Runs 001, 003, and 004 show essentially the same healthy operating pattern.
