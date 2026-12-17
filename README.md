# OS Laboratory Activity 3

## Multilevel Queue and Real-Time CPU Scheduling

### Student Information

- Name: Yestin Paraguya
- Course and Section: BCA151 Operating Systems Lab
- Instructor: ____________________
- Date Submitted: ____________________
- Date Prepared: 17 December 2026

### I. Introduction

This laboratory uses three Python simulations to compare how a single CPU schedules interactive, batch, and periodic real-time work. MLQ measures how long processes wait and how quickly they finish. RMS and EDF check whether each periodic job finishes by its own deadline.

### II. Objectives

- Explain how MLQ, RMS, and EDF select their next process or job.
- Implement strict-priority MLQ with Round Robin and FCFS.
- Simulate preemptive RMS and EDF and read their Gantt charts.
- Calculate waiting time, turnaround time, utilization, and deadline compliance.
- Record simulation code, output, and execution evidence in a GitHub repository.

### III. Scheduling Algorithms

1. **MLQ** assigns each process to a fixed queue. Queue 1 uses a 2 ms Round Robin quantum and has strict priority. Queue 2 uses FCFS and resumes an interrupted batch process before starting the next.
2. **RMS** assigns higher fixed priority to tasks with shorter periods. It chooses the highest-priority task with a ready job.
3. **EDF** chooses the ready job with the earliest absolute deadline. An earlier release time, then task ID, breaks deadline ties.

### IV. Program Implementation

The simulations advance in 1 ms ticks and ignore switching overhead. The MLQ program admits new arrivals, checks Queue 1 before Queue 2, and keeps a running batch process's remaining burst if a Queue 1 process interrupts it. Each real-time program creates one job per release and stores that job's remaining execution, absolute deadline, and completion. A job with no completion by its deadline is marked MISSED. A job with a deadline beyond the horizon and no completion is PENDING. Both programs exclude expired jobs from further execution. The Gantt chart merges consecutive ticks with the same CPU label.

Run from the repository root with Python 3. The programs use only the standard library.

```text
python multilevel_queue/mlq.py
python real_time_scheduling/rms.py
python real_time_scheduling/edf.py
```

### V. Test Data

All times are in milliseconds.

| Process | Arrival | CPU burst | Queue |
| --- | ---: | ---: | --- |
| P1 | 0 | 5 | 1 |
| P2 | 1 | 4 | 1 |
| P3 | 0 | 6 | 2 |
| P4 | 2 | 3 | 2 |
| P5 | 3 | 2 | 1 |

| Periodic task | Execution C | Period T | Relative deadline D |
| --- | ---: | ---: | ---: |
| T1 | 1 | 4 | 4 |
| T2 | 1 | 5 | 5 |
| T3 | 2 | 10 | 10 |

RMS and EDF release all three tasks at time 0 and then at their own periods. The simulation covers [0, 20) ms and checks deadlines through 20 ms.

### VI. Results and Discussion

Each Gantt interval [start–end] occupies the CPU from start up to end. AT is arrival time, BT is burst time, CT is completion time, TAT is turnaround time, and WT is waiting time.


#### Multilevel Queue

```text
P1 [0–2] | P2 [2–4] | P1 [4–6] | P5 [6–8]
P2 [8–10] | P1 [10–11] | P3 [11–17] | P4 [17–20]
```

| PID | AT | BT | CT | TAT | WT |
| --- | --- | --- | --- | --- | --- |
| P1 | 0 | 5 | 11 | 11 | 6 |
| P2 | 1 | 4 | 10 | 9 | 5 |
| P3 | 0 | 6 | 17 | 17 | 11 |
| P4 | 2 | 3 | 20 | 18 | 15 |
| P5 | 3 | 2 | 8 | 5 | 3 |

Queue 1 occupied the CPU from 0 to 11 ms. P1 ran from 0 to 2 ms even though P2 arrived at 1 ms. The arrival of a peer did not interrupt P1's 2 ms quantum. P5 arrived at 3 ms, after P1 had already rejoined the ready queue at 2 ms, so P1 took its second turn before P5.

The batch queue waited until all three interactive processes finished. P3 arrived at 0 ms and ran before P4, which arrived at 2 ms, so Queue 2 followed FCFS. The base workload shows that Queue 1 takes precedence, but it does not trigger an interruption of a running batch job because P3 starts after the last Queue 1 process finishes.

Turnaround is completion minus arrival. Waiting is turnaround minus CPU burst. P4 finished at 20 ms after arriving at 2 ms, so its turnaround was 18 ms and its waiting time was 18 − 3 = 15 ms. Total turnaround was 60 ms and total waiting was 40 ms. Dividing each total by five gives averages of 12.00 ms and 8.00 ms. The CPU executed for all 20 ms, giving 100% simulated utilization over this batch.

[Saved MLQ output](outputs/mlq_output.txt)

![MLQ run in the VS Code integrated terminal](screenshots/mlq_execution.png)

#### Rate Monotonic Scheduling

```text
T1 [0–1] | T2 [1–2] | T3 [2–4] | T1 [4–5]
T2 [5–6] | IDLE [6–8] | T1 [8–9] | IDLE [9–10]
T2 [10–11] | T3 [11–12] | T1 [12–13] | T3 [13–14]
IDLE [14–15] | T2 [15–16] | T1 [16–17] | IDLE [17–20]
```

| Task | Release | Deadline | Completion | Status |
| --- | --- | --- | --- | --- |
| T1 | 0 | 4 | 1 | MET |
| T2 | 0 | 5 | 2 | MET |
| T3 | 0 | 10 | 4 | MET |
| T1 | 4 | 8 | 5 | MET |
| T2 | 5 | 10 | 6 | MET |
| T1 | 8 | 12 | 9 | MET |
| T2 | 10 | 15 | 11 | MET |
| T3 | 10 | 20 | 14 | MET |
| T1 | 12 | 16 | 13 | MET |
| T2 | 15 | 20 | 16 | MET |
| T1 | 16 | 20 | 17 | MET |

RMS assigned fixed priorities T1 > T2 > T3 because their periods are 4, 5, and 10 ms. At 10 ms, the new T2 and T3 jobs were ready, so T2 ran first. At 12 ms, a new T1 job interrupted T3 with 1 ms remaining. T3 resumed at 13 ms and completed at 14 ms, before its 20 ms deadline.

The task set demands 1/4 + 1/5 + 2/10 = 0.65, or 65% of one CPU. The trace confirms 13 busy ticks and 7 idle ticks over 20 ms. The three-task sufficient RMS bound is 3 × (2^(1/3) − 1) ≈ 77.98%. The task set passes that test and all 11 jobs due by 20 ms met their deadlines. A completion at the deadline would also count as MET.

[Saved RMS output](outputs/rms_output.txt)

![RMS run in the VS Code integrated terminal](screenshots/rms_execution.png)

#### Earliest Deadline First

```text
T1 [0–1] | T2 [1–2] | T3 [2–4] | T1 [4–5]
T2 [5–6] | IDLE [6–8] | T1 [8–9] | IDLE [9–10]
T2 [10–11] | T3 [11–12] | T1 [12–13] | T3 [13–14]
IDLE [14–15] | T2 [15–16] | T1 [16–17] | IDLE [17–20]
```

| Task | Release | Deadline | Completion | Status |
| --- | --- | --- | --- | --- |
| T1 | 0 | 4 | 1 | MET |
| T2 | 0 | 5 | 2 | MET |
| T3 | 0 | 10 | 4 | MET |
| T1 | 4 | 8 | 5 | MET |
| T2 | 5 | 10 | 6 | MET |
| T1 | 8 | 12 | 9 | MET |
| T2 | 10 | 15 | 11 | MET |
| T3 | 10 | 20 | 14 | MET |
| T1 | 12 | 16 | 13 | MET |
| T2 | 15 | 20 | 16 | MET |
| T1 | 16 | 20 | 17 | MET |

EDF orders ready jobs by absolute deadline, calculated as release time plus relative deadline. At 10 ms, T2 was due at 15 ms and T3 at 20 ms, so T2 ran first. At 12 ms, the newly released T1 job was due at 16 ms and preempted T3, which resumed at 13 ms with its remaining 1 ms.

EDF made the same choices as RMS for this dataset. At every point where jobs competed in the observed trace, the shorter-period task also had the earlier absolute deadline. Both timelines had 13 busy ticks and 7 idle ticks. EDF passed the classical 65% ≤ 100% utilization test and all 11 jobs met their deadlines. That utilization test assumes independent, preemptible periodic jobs on one processor, deadlines equal to periods, and zero scheduling overhead.

[Saved EDF output](outputs/edf_output.txt)

![EDF run in the VS Code integrated terminal](screenshots/edf_execution.png)

### VII. Algorithm Comparison

| Criterion | MLQ | RMS | EDF |
| --- | --- | --- | --- |
| Scheduling basis | Process queue | Task period | Job absolute deadline |
| Priority | Fixed between queues | Fixed per task | Dynamic across ready jobs |
| Preemption | Quantum expiration and higher queue | Higher-priority ready job | Earlier-deadline ready job |
| Main application | Interactive and batch classes | Periodic real-time tasks | Deadline-driven jobs |
| Deadline tracking | Absent from this model | Per job | Per job |

MLQ schedules process classes. Its 2 ms Round Robin policy shares CPU time among interactive processes, while FCFS keeps batches in arrival order. Strict priority can make batch jobs wait indefinitely if the interactive queue never empties. The lab illustrates the delay with P3 and P4, which wait 11 ms and 15 ms.

RMS gives each periodic task a permanent priority based on its period. EDF ranks individual jobs by their absolute deadlines at each scheduling decision. This workload produced identical traces and zero misses for both, so the observed run gives neither algorithm a deadline advantage. The difference matters when period order and absolute-deadline order disagree.

#### Guide Questions

**1. What is the main difference between Multilevel Queue and Multilevel Feedback Queue scheduling?**

In basic MLQ, a process stays in its assigned queue. P3 stays in the batch queue even though it waits 11 ms. In a Multilevel Feedback Queue (MLFQ), the scheduler can move a process between queues according to its behavior or waiting time. A policy can demote a CPU-heavy process that repeatedly uses a full quantum and promote a waiting process through aging. The difference is whether queue membership changes during execution.

**2. Why does MLQ use different scheduling algorithms for different process queues?**

Different process classes have different needs. Interactive processes benefit from a quick first turn, so Queue 1 uses a 2 ms Round Robin quantum and sends unfinished processes to the back after each turn. Batch jobs can use simple FCFS ordering within Queue 2. The policy between queues is strict priority, so the batch queue may wait even though its own ordering is fair by arrival.

**3. How does RMS determine which task receives the CPU first?**

RMS chooses the ready job from the task with the shortest period. At time 0, all three tasks release jobs. T1 runs first because its 4 ms period is shorter than T2's 5 ms and T3's 10 ms periods. RMS compares periods among ready jobs, so a higher-priority task that has no ready job does not occupy the processor.

**4. Why is RMS considered a fixed-priority scheduling algorithm?**

RMS assigns priorities from periods, which stay constant for the configured task set. Every job released by T1 inherits the same highest priority. When T1 preempts T3 at 12 ms, the set of ready jobs changes, but the priority order T1 > T2 > T3 stays the same.

**5. How does EDF determine which task should execute next?**

EDF computes each ready job's absolute deadline as its release time plus its relative deadline and chooses the earliest value. At 10 ms, T2's deadline is 15 ms and T3's is 20 ms, so T2 runs. When deadlines are equal, this program chooses the earlier release and then the task ID to make the result deterministic.

**6. Why is EDF considered a dynamic-priority scheduling algorithm?**

EDF compares jobs using their individual due times. Those due times stay fixed for each job, but a task's successive jobs have different absolute deadlines, and new releases can change which ready job ranks first. For example, T2 released at 10 ms was due at 15 ms, while T2 released at 15 ms was due at 20 ms.

**7. What happens when a newly released task has an earlier deadline than the currently running task under EDF?**

Preemptive EDF gives the CPU to the newly released job at the next scheduling decision and keeps the interrupted job's remaining execution time. At 12 ms, T1 arrives with a deadline of 16 ms, earlier than the running T3 job's deadline of 20 ms. T1 finishes at 13 ms, and T3 then uses its remaining millisecond and finishes at 14 ms.

**8. Why is CPU utilization important in real-time scheduling?**

Utilization estimates how much long-run CPU capacity a periodic task set requires. Summing C/T gives 65% for this workload, which leaves 35% of the ideal processor capacity unused. That lets us apply the RMS sufficient bound and the classical EDF test. A schedulability check also needs the timing assumptions, because blocking, overhead, shorter deadlines, or tightly grouped releases can reduce the time available before an individual deadline.

**9. Can a task set with CPU utilization below 100% still miss a deadline? Explain the conditions under which this may happen.**

Yes. Consider two synchronous jobs that repeat, A with execution 2 ms and period/deadline 5 ms, and B with execution 4 ms and period/deadline 7 ms. Their utilization is 2/5 + 4/7 ≈ 97.14%. Under RMS, A runs from 0 to 2 ms, B runs from 2 to 5 ms, and A's next job runs from 5 to 7 ms. B has received only 3 of its required 4 ms when its deadline arrives. Below 100% is sufficient for classical preemptive EDF only under its ideal assumptions. A deadline shorter than its period, blocking, or unmodeled scheduling overhead can make the simple utilization test insufficient.

**10. Which algorithm would you recommend for periodic real-time tasks, RMS or EDF? Justify your answer.**

For this lab workload I would choose RMS. The task periods are known, the 65% load is below the 77.98% sufficient bound, and all 11 jobs met their deadlines. Fixed priorities also make the schedule easier to explain and audit. For a heavier set of independent periodic tasks on a single preemptive processor with deadlines equal to periods, EDF can schedule feasible workloads up to 100% utilization under the ideal model. In a deployment I would include measured or bounded scheduling overhead and blocking before relying on either result.

### VIII. Conclusion

The MLQ trace shows how queue policy affects individual processes. Queue 1 received all of the first 11 ms, and the batch processes waited longer than any interactive process. The RMS and EDF traces show why a real-time scheduler tracks each job separately. T3's second job was interrupted at 12 ms, resumed at 13 ms, and still met its deadline. Both algorithms completed 11 of 11 jobs on time in this 20 ms simulation. The lab linked each result to the decision that produced it, from a Round Robin quantum expiring to a newly released job taking priority.

Course references: Lecture 3A, slides 5–13 and 46–50, for scheduling metrics, preemption, FCFS, and Round Robin. Lecture 4, slides 2–8 and 9–37, for MLQ, MLFQ, periodic jobs, RMS, EDF, and utilization.
