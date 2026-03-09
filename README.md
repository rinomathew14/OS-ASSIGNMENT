#include <stdio.h>
#include <string.h>

int main()
{
    int n, i, time = 0, completed = 0;
    char pid[10][10];
    int at[10], bt[10], pr[10];
    int rt[10], wt[10], tat[10];
    int finish;

    printf("Enter number of processes:\n");
    scanf("%d", &n);

    for(i = 0; i < n; i++)
    {
        scanf("%s %d %d %d", pid[i], &at[i], &bt[i], &pr[i]);
        rt[i] = bt[i]; // remaining time
    }

    while(completed < n)
    {
        int idx = -1;
        int min_pr = 999;

        for(i = 0; i < n; i++)
        {
            if(at[i] <= time && rt[i] > 0)
            {
                if(pr[i] < min_pr)
                {
                    min_pr = pr[i];
                    idx = i;
                }
            }
        }

        if(idx != -1)
        {
            rt[idx]--;
            time++;

            if(rt[idx] == 0)
            {
                completed++;
                finish = time;
                tat[idx] = finish - at[idx];
                wt[idx] = tat[idx] - bt[idx];
            }
        }
        else
        {
            time++;
        }
    }

    float avg_wt = 0, avg_tat = 0;

    printf("Waiting Time:\n");
    for(i = 0; i < n; i++)
    {
        printf("%s %d\n", pid[i], wt[i]);
        avg_wt += wt[i];
    }

    printf("Turnaround Time:\n");
    for(i = 0; i < n; i++)
    {
        printf("%s %d\n", pid[i], tat[i]);
        avg_tat += tat[i];
    }

    printf("Average Waiting Time: %.2f\n", avg_wt/n);
    printf("Average Turnaround Time: %.2f\n", avg_tat/n);

    return 0;
}
