# Queue Scheduling — Arrival Order vs. Shortest Job First

**Technical University of Crete (TUC) · June 2023**<br>
TEL 422 · Large and Social Networks · [Programming project report](TEL422_Report_Team10.pdf)

What happens when a job that takes 201 time units arrives just before a job that takes one? We simulated three single-server queues in Python to see how the order of service affects waiting time.

<p align="center">
  <img src="simulation_results.png" width="571" alt="At the highest load, the first-come, first-served curve rises above 700 time units. The shortest-job-first curve stays close to 100.">
</p>

*All three simulations from the final notebook cell. At the highest load, jobs in the mixed queue waited about 720 time units on average in arrival order, compared with about 105 when short jobs went first.*

## Three queues with the same average job length

Each experiment used a mean service time of **5 time units**. What changed was how often a very long job appeared and which job the server picked next.

| Queue | Job length | Which job goes next? |
| --- | --- | --- |
| M/M/1 | Exponential, mean 5 | Earliest arrival |
| M/G/1 · First come, first served (FCFS) | 1 unit for 98% of jobs, 201 for 2% | Earliest arrival |
| M/G/1 · Shortest job first (SJF) | Same mix of short and long jobs | A short job, if one is waiting |

That 2% matters. In a typical mix of 100 jobs, **98 short jobs need 98 time units**, while **two long jobs need 402**. A single long job can keep many short jobs waiting. Giving short jobs priority reduces that delay, but a long job can keep getting pushed back as new jobs arrive.

## Simulation and theory

<p align="center">
  <img src="docs/mm1.png" width="275" alt="M/M/1 simulation and theory stay close at low loads and diverge at the highest load.">
  <img src="docs/fcfs.png" width="275" alt="First come, first served. The simulated waiting time rises above the theoretical curve at high load.">
  <img src="docs/sjf.png" width="275" alt="Shortest job first. The simulated waiting time stays below the theoretical curve at high load.">
</p>

*From left to right, M/M/1, FCFS and SJF. Each plot compares a separate simulation run in blue with the theoretical curve in orange. The vertical scales differ.*

The largest gaps appear at high load. In the SJF run, a long job may still be waiting when the simulation ends. The notebook only counts a job’s wait when service starts, so those unfinished waits are missing from the average.

## Reading the notebook

The first three cells of the Python notebook each simulate one queue. The fourth runs all three again for the comparison at the top. Each run covers 10,000 time steps at each of nine load levels.

The original plots label the horizontal axis as arrival rate. The values from 0.1 to 0.9 are the **load** used by the notebook. It divides each value by 5 to get the arrival rate. The vertical axis measures time spent waiting before service begins.

## Team members

- Χρήστος Ιωαννίδης
- Ηλέκτρα-Δέσποινα Παπαματθαιάκη
