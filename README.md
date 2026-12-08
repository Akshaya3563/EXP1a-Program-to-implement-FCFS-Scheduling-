# Program-to-implement-FCFS-Scheduling-
# Experiment 1: FCFS CPU Scheduling Algorithm

## Aim
To write and execute a C program to implement the First Come First Serve (FCFS) CPU Scheduling Algorithm and calculate the Waiting Time and Turnaround Time for each process.

## Algorithm

**FCFS (First Come First Serve) Scheduling**

1. Start.
2. Read the number of processes `n`.
3. Input the burst time (BT) for each process.
4. Initialize the waiting time of the first process: `WT[0] = 0`.
5. Calculate the waiting time for the remaining processes:

   `WT[i] = WT[i-1] + BT[i-1]`

6. Calculate the turnaround time for each process:

   `TAT[i] = WT[i] + BT[i]`

7. Calculate the average waiting time:

   `Average WT = Sum of all WT / n`

8. Calculate the average turnaround time:

   `Average TAT = Sum of all TAT / n`

9. Display the Process ID, Burst Time, Waiting Time, and Turnaround Time.
10. Display the Average Waiting Time and Average Turnaround Time.
11. Stop.

## Procedure for Executing the C Program

1. Open a C programming environment (GCC, Turbo C, Code::Blocks, or Dev-C++).
2. Create a new C source file.
3. Type or paste the FCFS scheduling program.
4. Save the file with the `.c` extension (e.g., `fcfs.c`).
5. Compile the program.
6. Run the compiled program.
7. Enter the number of processes and their burst times.
8. Observe the waiting time, turnaround time, average waiting time, and average turnaround time.
9. Verify that processes are executed in FCFS order.

## Program

```c
#include <stdio.h>

int main() {
    int n, i;
    int bt[20], wt[20], tat[20];
    float avg_wt = 0, avg_tat = 0;

    printf("Enter number of processes: ");
    scanf("%d", &n);

    for(i = 0; i < n; i++) {
        printf("Enter Burst Time for P%d: ", i + 1);
        scanf("%d", &bt[i]);
    }

    wt[0] = 0;

    for(i = 1; i < n; i++) {
        wt[i] = wt[i - 1] + bt[i - 1];
    }

    for(i = 0; i < n; i++) {
        tat[i] = wt[i] + bt[i];
    }

    printf("\nProcess\tBT\tWT\tTAT\n");

    for(i = 0; i < n; i++) {
        printf("P%d\t%d\t%d\t%d\n",
               i + 1, bt[i], wt[i], tat[i]);

        avg_wt += wt[i];
        avg_tat += tat[i];
    }

    printf("\nAverage Waiting Time = %.2f", avg_wt / n);
    printf("\nAverage Turnaround Time = %.2f\n", avg_tat / n);

    return 0;
}
```

## Output

<img width="603" height="473" alt="image" src="https://github.com/user-attachments/assets/31ee814c-6574-4bd0-9da5-2d51d883a358" />


## Result

Thus, the C program to implement the First Come First Serve (FCFS) CPU Scheduling Algorithm was executed successfully, and the Waiting Time, Turnaround Time, Average Waiting Time, and Average Turnaround Time were obtained.
