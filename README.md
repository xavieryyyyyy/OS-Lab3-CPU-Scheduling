# OS Laboratory Activity 3

## Multilevel Queue and Real-Time CPU Scheduling

### Student Information

- Name: Yestin Paraguya
- Course and Section: BCA151 Operating Systems Lab
- Instructor: ____________________
- Date Submitted: ____________________

### I. Introduction

I used three Python simulations to compare how one CPU handles interactive processes, batch jobs, and periodic tasks. For MLQ, I looked at waiting and turnaround times. For RMS and EDF, I checked each job's completion time against its deadline.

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

I followed Queue 1 from 0 to 11 ms on the Gantt chart. P1 kept the CPU until its 2 ms turn ended, even though P2 arrived at 1 ms. When P5 arrived at 3 ms, P1 was already back in the ready queue, which explains why P1 got its second turn before P5.

I checked Queue 2 using arrival order. P3 arrived at 0 ms and started at 11 ms, ahead of P4, which arrived at 2 ms. The interactive queue had already finished when P3 started, so there was no batch preemption in this run.

To get turnaround time, I subtracted arrival time from completion time. For waiting time, I then subtracted the CPU burst. P4 arrived at 2 ms and finished at 20 ms, so its turnaround time was 18 ms. Subtracting its 3 ms burst gives a 15 ms wait. Across the five processes, I got 60 ms of total turnaround and 40 ms of total waiting. The averages were 12 ms and 8 ms. The CPU was busy for all 20 ms.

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

I ranked T1, T2, and T3 by their periods of 4, 5, and 10 ms. At 10 ms, T2 and T3 were both ready, so T2 ran first. I could see the fixed priority order again at 12 ms when a new T1 job interrupted T3. T3 had 1 ms left, resumed at 13 ms, and finished at 14 ms. Its deadline was 20 ms.

I calculated utilization as 1/4 + 1/5 + 2/10 = 65%. The chart gave me the same result because the CPU was busy for 13 of the 20 ms. For three tasks, the sufficient RMS bound is 3 × (2^(1/3) − 1), or about 77.98%. The workload passed the bound, and all 11 jobs due by 20 ms finished on time.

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

I used release time plus relative deadline to find each job's absolute deadline. At 10 ms, T2 was due at 15 ms and T3 at 20 ms, so EDF ran T2 first. At 12 ms, the new T1 job was due at 16 ms and took the CPU from T3. T3 picked up its last millisecond at 13 ms.

I got the same Gantt chart as RMS. In the slots where ready jobs competed, the shorter-period task also had the earlier absolute deadline. The CPU was busy for 13 ms and idle for 7 ms, and all 11 jobs met their deadlines. The 65% load passes EDF's 100% test for independent, preemptible jobs on one CPU when deadlines equal periods and scheduling overhead is ignored.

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

In MLQ, I compared how long the interactive and batch processes waited. P3 waited 11 ms and P4 waited 15 ms because Queue 2 needed Queue 1 to empty first. With a steady stream of interactive work, the batch queue could wait indefinitely.

I got the same execution order from RMS and EDF for this workload. RMS picks among ready jobs using their tasks' periods, and EDF compares the jobs' actual due times. I would expect different schedules if a job from a lower-priority RMS task were due sooner than the job running under RMS.

#### Guide Questions

**1. What is the main difference between Multilevel Queue and Multilevel Feedback Queue scheduling?**

The difference I see is whether a process can change queues. In MLQ, P3 stayed in the batch queue for its whole 11 ms wait. In MLFQ, the scheduler can move processes. It might move a process down after it repeatedly uses its full time slice, or move it up after it has waited a long time. That second rule is called aging.

**2. Why does MLQ use different scheduling algorithms for different process queues?**

I would use Round Robin for interactive work because each ready process gets a turn. In this lab, an unfinished process goes to the back of Queue 1 after 2 ms. FCFS is simpler for batch work because jobs run in arrival order within Queue 2. A batch job can still wait a long time if Queue 1 stays busy.

**3. How does RMS determine which task receives the CPU first?**

I look at the jobs that are ready and compare their task periods. At 0 ms, all three tasks had a job ready. T1 ran first because its 4 ms period was shorter than T2's 5 ms and T3's 10 ms. When T1 has no ready job, the scheduler can run the next eligible task.

**4. Why is RMS considered a fixed-priority scheduling algorithm?**

I can write T1 > T2 > T3 once for this dataset because the task periods stay the same. Every new T1 job gets that same top priority. When a T1 job arrived at 12 ms, it changed which jobs were ready. The order of their priorities stayed fixed.

**5. How does EDF determine which task should execute next?**

I add each ready job's release time and relative deadline, then pick the job with the earliest result. At 10 ms, that gives 15 ms for T2 and 20 ms for T3, so T2 goes first. If two jobs are due at the same time, the program checks release time first and task ID if they were also released together.

**6. Why is EDF considered a dynamic-priority scheduling algorithm?**

I compare the deadlines of individual jobs each time EDF picks what to run. For example, the T2 job released at 10 ms was due at 15 ms, and the next T2 job was due at 20 ms. When new jobs arrive, one of them can rank ahead of a job that was already ready. A job's own deadline stays fixed.

**7. What happens when a newly released task has an earlier deadline than the currently running task under EDF?**

The earlier-deadline job takes over. I can point to 12 ms in the chart, when T1 arrived with a deadline of 16 ms and interrupted T3, which was due at 20 ms. T3 kept its remaining millisecond of work. It resumed after T1 finished at 13 ms and completed at 14 ms.

**8. Why is CPU utilization important in real-time scheduling?**

I use utilization to estimate how much CPU time the periodic tasks need. Adding their C/T values gave me 65%, so they use about two-thirds of the simulated CPU. That number is useful for the RMS and EDF checks. I still have to look at the deadlines and the assumptions behind each test, especially if jobs can block or switching takes time.

**9. Can a task set with CPU utilization below 100% still miss a deadline? Explain the conditions under which this may happen.**

Yes. I can show it with two tasks released at 0 ms. A needs 2 ms every 5 ms, and B needs 4 ms every 7 ms. Their deadlines equal their periods, and the total load is about 97.14%. Under RMS, A runs from 0 to 2 ms and again from 5 to 7 ms. B only gets the 3 ms between A's turns, so it misses its deadline at 7 ms. Shorter deadlines, blocking, or time spent switching can also make average utilization alone an incomplete check.

**10. Which algorithm would you recommend for periodic real-time tasks, RMS or EDF? Justify your answer.**

I would choose RMS for the tasks in this lab. The periods are fixed, the 65% utilization falls below the 77.98% sufficient bound, and all 11 jobs finished on time. I also find it easier to explain decisions when the priority order stays fixed. I would consider EDF for a heavier workload with independent, preemptible tasks and deadlines equal to their periods. In that model, EDF can schedule task sets with utilization up to 100%.

### VIII. Conclusion

Reading the Gantt charts helped me see what each scheduler was doing at the point where it mattered. In MLQ, serving Queue 1 first explains why the two batch processes waited the longest. In both real-time runs, I could follow T3's second job as it stopped at 12 ms, resumed at 13 ms, and still met its deadline. RMS and EDF made the same choices for this task set. I would check the priority rule against the actual job deadlines before assuming that would happen with a different dataset.
