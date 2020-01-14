# Task (Process)

### Process Hierarchy
- RT 프로세스
   + 0~99 사이 우선권을 갖고 있습니다.
   + 일반 프로세스에 비해 높은 우선권으로 실행하므로 빠르고 신속히 처리하도록 구현해야 합니다.
   + 스케줄러 정책은 SCHED_FIFO 이며 우선 순위가 더 높은 RT 프로세스가 없으면 계속 CPU를 점유해 사용합니다. 런큐 내 서브 런큐 중 RT 프로세스를 관리하는 RT 프로세스 런큐가 있으며 struct rt_rq 구조체로 구현돼 있습니다.
- 일반 프로세스
   + 100~139 사이 우선권을 갖고 있습니다. CFS 스케줄러 클래스로 실행되며 대부분 프로세스가 이 범주에 속해 있습니다.
   + CFS 스케줄러 정책에 따라 SCHED_NORMAL 스케줄링 정책으로 CFS 스케줄러는 시분할 방식으로 프로세스를 관리합니다. 



# CPU
This [link](http://egloos.zum.com/rousalome/v/9990651) is absolutely useful! It explains how to manage the states of the CPUs.

## Process State
The process states defined in kernel are like below. Each process has one of these states, and scheduled by it.
```
#define TASK_RUNNING
#define TASK_INTERRUPTIBLE 1
#define TASK_UNINTERRUPTIBLE 2
```
1. `TASK_RUNNING`: **[Ready]** After inserted in run Q, process waits to be scheduled.
2. `TASK_RUNNING`: **[Run]** The process is actually running on a CPU.
3. `TASK_INTERRUPTIBLE`: [Block] The process is **blocked** until it is waked up. When it wakes up, it becomes `TASK_RUNNING`(Ready) state.
4. `TASK_UNINTERRUPTIBLE`: The process is **blocked**, and it can be waked only when the specific event occurs.

> #### How to distinguish '1' and '2'?
> `curr` field in `struct rq` contains the task discriptor address currently running on CPU. Kernel should access `struct rq` to get the process state which occupies the CPU currently.

```
struct rq {
    ...

    struct task_struct *curr, *idle, *stop;

    ...
}
```

`task_current` is the useful function to check whether the `@task_struct *p` is currently running on CPU.
- If `p` is running on the current CPU `rq`, then return 1.
- else, then return 0. 
```
static inline int task_current(struct rq *rq, struct task_struct *p)
{
    return rq->curr == p;
}
```
#### `task_current` example
```
void do_set_cpus_allowed(struct task_struct *p, const struct cpumask *new_mask)
{
    struct rq *rq = task_rq(p);         // <--- get run Q of task 'p' 
    bool queued, running;

    lockdep_assert_held(&p->pi_lock);

    queued = task_on_rq_queued(p); 
    running = task_current(rq, p);      // <--- check when 'p' is in RUN state in current CPU run queue('rq')

    ...
}
```


---

# core.c

```
static inline
int select_task_rq(struct task_struct *p, int sd_flags, int wake_flags)
{
    int cpu = p->sched_class->select_task_rq(p, sd_flags, wake_flags);

    /*
     * In order not to call set_task_cpu() on a blocking task we need
     * to rely on ttwu() to place the task on a valid ->cpus_allowed
     * cpu.
     *
     * Since this is common to all placement strategies, this lives here.
     *
     * [ this allows ->select_task() to simply return task_cpu(p) and
     *   not worry about this generic constraint ]
     */
    if (unlikely(!cpumask_test_cpu(cpu, tsk_cpus_allowed(p)) || !cpu_online(cpu)))
        cpu = select_fallback_rq(task_cpu(p), p);

    return cpu;
}
```
#### select_task_rq
- 새로운 프로세스를 실행시키는 fork()나  sleep 상태에 깨어날 때, 로드 밸런싱을 위해, 부모 프로세스가 수행되던 혹은 sleep 전에 수행됐던 cpu에서 계속 실행할지, 아니면 다른 cpu로 옮겨 실행 시킬지를 결정하는 함수입니다.
- 일종의 passive한 load balancing이라 할 수 있고 , active한 load balancing은 rebalance_domain()함수라 할 수 있습니다.
- p->sched_class->select_task_rq 에 해당하는 cfs 함수는 select_task_rq_fair()이며 이 함수의 핵심은 wake_affine(), effective_load() 입니다.
- 이 중 effecive_load()함수는 한 마디로 태스크 a를 cpu A 혹은 cpu B의 실행 큐에 넣었을 때, 어떤 real time slice를 갖는지
계산 해 보는 함수입니다.(실제는 이전 로드와의 차이값 비교)
- 여기서 각 각의 cpu에 대한 그룹 C와 D는 shares에 따른 실행 비율이 정해지고, 각 cpu 별로 스케쥴링 그룹에 속한 process의 실행 비율이
유지 되는 구조 입니다.
- effiective_load를 통해 좀 더 많은 real time slice를 갖는 큐에 프로세스를 할당하는 정책이, cpu를 더 효율적으로 사용하게 됩니다.
(user 응답시간등)

