# OS Laboratory Activity 3

## Multilevel Queue and Real-Time CPU Scheduling

### Student Information

- Name: Yestin Paraguya
- Course and Section: BCA151 Operating Systems Lab, B186.1
- Instructor: Maria Fe P. Bahinting
- Date Submitted: ____________________

### I. Introduction

This lab compares three scheduling algorithms on one CPU. The MLQ run tracks waiting and turnaround times for interactive and batch processes. The RMS and EDF runs check whether each periodic job finishes by its deadline.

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

Queue 1 kept the CPU from 0 to 11 ms. P2 arrived at 1 ms, halfway through P1's turn, so P1 ran until its 2 ms time slice ended. By the time P5 arrived at 3 ms, P1 was already back in the ready queue. That's why P1 got its second turn first.

The batch jobs ran in arrival order after Queue 1 cleared. P3 arrived at 0 ms and started at 11 ms, ahead of P4, which arrived at 2 ms. No interactive jobs arrived after P3 started, so neither batch job was interrupted.

P4 arrived at 2 ms and finished at 20 ms. Subtracting its arrival time gives an 18 ms turnaround, and subtracting its 3 ms CPU burst leaves 15 ms of waiting. Across five processes, 60 ÷ 5 gives an average turnaround of 12 ms, and 40 ÷ 5 gives an average wait of 8 ms. The CPU stayed busy for all 20 ms.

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

T1 had the highest priority with a 4 ms period, followed by T2 at 5 ms and T3 at 10 ms. When T2 and T3 were both ready at 10 ms, T2 ran first. A new T1 job interrupted T3 at 12 ms. T3 came back at 13 ms and used its last millisecond of CPU time, finishing 6 ms before its deadline.

Adding the three execution-time-to-period ratios gives 1/4 + 1/5 + 2/10 = 65%. That matches the 13 busy milliseconds in the 20 ms chart. For three tasks, the sufficient RMS bound is 3 × (2^(1/3) − 1), about 77.98%. The workload was below the bound, and every job due by 20 ms finished on time.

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

For each job, the absolute deadline is its release time plus its relative deadline. At 10 ms, T2 was due at 15 ms and T3 at 20 ms, so EDF ran T2 first. T1 arrived at 12 ms with a deadline of 16 ms, which put it ahead of the running T3 job. T3 resumed at 13 ms for its last millisecond.

EDF produced the same chart as RMS. When ready jobs competed in this run, the shorter-period task also had the earlier deadline. Both schedules used 13 of the 20 ms and met all 11 deadlines. The 65% load passes the classical EDF check, which allows up to 100% for independent, preemptible tasks on one processor when deadlines equal periods and switching overhead is ignored.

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

P3 waited 11 ms and P4 waited 15 ms because MLQ gives the interactive queue priority over the batch queue. If interactive processes keep arriving and Queue 1 never empties, the batch queue can starve.

RMS uses the task's period to set its priority. EDF uses the deadline of each ready job. Both gave the same schedule here. The schedules can differ when a lower-priority RMS job has an earlier deadline than a higher-priority job that's ready to run.

#### Guide Questions

**1. What is the main difference between Multilevel Queue and Multilevel Feedback Queue scheduling?**

MLQ keeps a process in its assigned queue. P3 stayed in the batch queue for its whole 11 ms wait. MLFQ can move a process between queues. A process that repeatedly uses its full time slice can move down, and a process that has waited a long time can move up through aging.

**2. Why does MLQ use different scheduling algorithms for different process queues?**

Interactive processes need regular turns at the CPU, so Queue 1 uses Round Robin. After 2 ms, an unfinished process goes to the back of that queue. Batch jobs can run in arrival order under FCFS. They still have to wait for Queue 1 to clear.

**3. How does RMS determine which task receives the CPU first?**

RMS runs the ready job whose task has the shortest period. All three tasks released jobs at 0 ms, and T1 went first because its 4 ms period was the shortest. If T1 has no ready job, the CPU goes to the highest-priority task that does.

**4. Why is RMS considered a fixed-priority scheduling algorithm?**

The priorities come from the periods, which stay the same throughout the run. Every T1 job has the highest priority. When a new T1 job interrupted T3 at 12 ms, the set of ready jobs changed. The order stayed T1 > T2 > T3.

**5. How does EDF determine which task should execute next?**

EDF takes the ready job with the earliest absolute deadline. At 10 ms, T2 was due at 15 ms and T3 at 20 ms, so T2 ran first. If two deadlines tie, this program uses the earlier release time, then the task ID.

**6. Why is EDF considered a dynamic-priority scheduling algorithm?**

Priority can change as jobs arrive. T2's job released at 10 ms was due at 15 ms. Its next job, released at 15 ms, was due at 20 ms. Each job keeps its own deadline, and EDF compares that deadline with those of the other ready jobs.

**7. What happens when a newly released task has an earlier deadline than the currently running task under EDF?**

EDF interrupts the running job and saves its remaining execution time. At 12 ms, T1 was due at 16 ms and T3 was due at 20 ms, so T1 took over. After T1 finished, T3 resumed at 13 ms and finished at 14 ms.

**8. Why is CPU utilization important in real-time scheduling?**

Utilization measures how much CPU time periodic tasks need on average. Adding their C/T values gives 65% for this workload, leaving 35% of the simulated CPU idle. That number can be checked against the RMS bound and the EDF limit. Blocking or switching overhead can cut into the time available before a specific deadline.

**9. Can a task set with CPU utilization below 100% still miss a deadline? Explain the conditions under which this may happen.**

Yes. Suppose A needs 2 ms every 5 ms and B needs 4 ms every 7 ms. Both release a job at 0 ms, and each relative deadline equals its period. Their total utilization is 2/5 + 4/7, or about 97.14%. Under RMS, A runs from 0 to 2 ms and again from 5 to 7 ms. B gets only 3 ms before its 7 ms deadline, so it misses. Short deadlines, blocking, and switching overhead can also make a utilization figure alone insufficient.

**10. Which algorithm would you recommend for periodic real-time tasks, RMS or EDF? Justify your answer.**

I'd choose RMS for this workload. The periods are fixed, the 65% load is below the 77.98% bound, and all 11 jobs finished on time. A fixed priority order also makes it easy to explain which job runs next. For a heavier workload, EDF can schedule independent, preemptible tasks with deadlines equal to their periods at up to 100% utilization on one CPU under the ideal model.

### VIII. Conclusion

The Gantt charts helped me understand where the waiting time came from and how preemption worked. P3 and P4 waited for Queue 1 to clear. T3's second job was interrupted at 12 ms in both real-time runs, then finished at 14 ms with time left before its deadline. For another workload, I'd compare the periods and deadlines before expecting RMS and EDF to produce the same schedule.
