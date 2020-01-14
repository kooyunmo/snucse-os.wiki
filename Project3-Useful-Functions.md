# wait queue에 관하여

`schedule_timeout(timeout)`나 `schedule()`를 통하여 스스로 양보하는(잠드는) task가
어떤 동작에 의해 깨어 나고 싶을 때 `wait.h`에서 제공하는 function를 사용하면 된다.

- `wait_queue_t`는 task 와 어떤 함수를 저장 할 수 있다.
- `wait_queue_t`는 `DECLARE_WAITQUEUE` 매크로나 `init_waitqueue_entry` 함수를 통하여 초기화 시키고
- `wait_queue_head_t`는 `wait_queue_t` 가 연결 되는 head를 가리킨다.
    + `wait_queue_head_t`는 `DECLARE_WAIT_QUEUE_HEAD` 매크로나 `init_waitqueue_head` 함수를 통하여 초기화 시킨다.

작동 시퀀스는 다음과 같다.
1. `set_current_state(TASK_INTERRUPTIBLE);`
2. `add_wait_queue(&wait_queue_head_t, &wait_queue_t);`
3. `schedule_timeout(timeout)`나 `schedule()` 로 양보한다(잠든다=run queue에서 빠진다)

...

4. `wake_up(&wait_head)`으로 양보한(잠든) task를 깨울 수 있는데 좀 더 명확히 표현 하면 wake_up 함수는 wait_head에 연결된 모든 `wait_queue_t` 중 nr_exclusive 개수 만큼 func 함수를 수행한다
    + 기본적으로 default_wake_function, nr_exclusive 는 대개 1
    + default_wake_function 함수는 wait_queue_t 의 private(task)를 run queue에 넣어서 스케쥴링에 의해 잠든 부분부터 깨우게 한다.


---

# wait는 어떻게 process를 rq에서 삭제할까?

1. `wait.h` 에 있는 `wait_event_interrupt`를 호출하게 되면 `DEFINE_WAIT` 매크로를 호출하게 되는데. 이 매크로는 process의 wait_queue에 queue의 이름과 current를 등록하게 된다.
   + 또한 func 항목에는 `autoremove_wake_function()`을 등록하여 차후 wake_up될때 호출 될 수 있도록 하고 있다.

2. busy wait를 처리
   + `wait_event_interrupt`를 호출 할 때 조건이 만족하지 않거나 wake_up signal이 있을때 까지 loop를 돌며 
   + `wait.c`에 있는 `prepare_to_wait()`함수를 호출하게된다. 
   + `prepare_to_wait()` 함수는 현재 process의 `wait_queue`가 `wait_queue_head`에 등록 되어 있지 않으면 `wait_queue_head list`에 등록하고 현재 `current`의 task_struct 상태를 `TASK_INTERRUPTIBLE`로 변경 해주는데, 이는 차후 runqueue에서 삭제하기 위한 중요한 조건이 된다.

3. wake_up signal이 있을 때 까지 `sched.c`에 있는 `schedule()`를 호출하게 되는데 **2**에서 설정한 `TASK_INTERRUPTIBLE` 때문에 아래 조건에 의해 `deactivate_task`가 호출 되면 runqueue에서 제거 된다. 

```
if (unlikely((prev->state & TASK_INTERRUPTIBLE) && unlikely(signal_pending(prev)))) 
{
    prev->state = TASK_RUNNING;
} else {
    deactivate_task(rq, prev, 1); 
}
```

> `signal_pending(struct task_struct *)`: 인자로 전달된 프로세스가 시그널을 받았는지 검사한다. 


# Wait상태의 process는 어떻게 rq에 등록될까?

잠들어 있던 프로세스가 깨어나는 방법은 다양하다. timeout이 된다든지, 어떤 조건( condition )에 만족할 경우라든지 아니면 누군가가 wake_up signal을 직접 보낼때 잠자던 프로세스가 깨어 난다.. 그럼 이때 깨어난 프로세스는 어떻게 다시 runqueue에 등록될까?
프로세스를 재우기 위해 `wait_event_interruptible()` 함수를 사용한 것 처럼 깨우는 함수도 `wake_up_interruptible()`을 사용하여 설명 하도록 하겠다..

1. 먼저 잠자던 프로세스를 깨우기 위해 `wait.h`에 있는 `wake_up_interruptible()`을 호출 한다.
2. `wake_up_interruptible()` 함수는 `sched.c`에 있는 `__wake_up()` 함수를 호출하고 
3. `wake_up()`함수는 다시 `__wake_up_common()`함수를 호출 한다.
4. `__wake_up_common()`함수는 등록된 `wait_queue`를 하나씩 찾아내며 생성시 등록된 func를 호출하게 되는데
5. 그 함수가 `wait.c`에 있는 `autoremove_wake_function()`이다. 
6. `autoremove_wake_function()`은 다시 sched.c에 있는 `default_wake_function()`을 호출 하고 정상적으로 처리되면 wait_queue를 삭제하게 된다. 
7. `default_wake_function()`으로 돌아가서 `default_wake_function()`는 `try_to_wake_up()` 함수를 호출 하게 되는데..
8. 바로 이 `try_to_wake_up()` 함수에서 `activate_task()`를 호출하여 runqueue에 다시 등록하게 되는것이다.


# 대기 상태 프로세스를 실행 시키는 함수

- `wake_up()`: 이벤트를 기다리는 프로세스 하나를 실행.
- `wake_up_interruptible()`: 시그널 수신이 가능한 상태에서 이벤트를 기다리는 프로세스 하나를 실행.
- `wake_up_all()`: 이벤트를 기다리는 프로세스 모두 실행.
- `wake_up_interruptible_all()`: 시그널 수신이 가능한 상태에서 이벤트를 기다리는 프로세스 모두 실행.
- `wake_up_all_sync`: 선점 요청이 없는 wake_up_all() 기능.
- `wake_up_interruptible_sync()`: 선점 요청이 없는 wake_up_interruptible_all() 기능.
- `wake_up_process()`: 지정한 프로세스 실행.

## 프로세스의 대기(Blocked) 상태: `TASK_INTERRUPTIBLE` 또는 `TASK_UNINTERRUPTIBLE`

프로세스 상태가 대기 중일때, 그 태스크 구조체는 스케줄링 큐에서 제거되어 특정 대기큐에 소속되는 것이 보통입니다. 입출력이 완료 되거나 기다리던 이벤트가 발생하면 대기 상태의 프로세스는 다시 준비(Ready) 상태가 되어 그 태스크 구조체를 스케줄링 큐로 복귀됩니다.

- 리눅스 운영체제의 경우, 대기 상태는 실질적으로 두 가지로 구분되는데, 첫째는 `TASK_INTERRUPTIBLE` 상태이고 다른 하나는 `TASK_UNINTERRUPTIBLE` 상태입니다.
- `TASK_UNINTERRUPTIBLE`: 대기 중에 해당 프로세스에 응급 이벤트의 발생을 알리는 신호가 전달되어도 원래의 기다리는 이벤트가 발생할 때 까지 대기를 유지하는 상태
- `TASK_INTERRUPTIBLE`: 신호에 의한 응급 처리를 위해 기다리던 이벤트에 대한 대기를 중지하고 준비 상태로 복귀하는 경우


# 프로세스를 재우고 깨우기

### 프로세스 재우기
```
void sleep_on(wait_queue_head_t *q)
{
    wait_queue_t wait;
    init_waitqueue_entry(&wait, current);
    current->state = TASK_UNINTERRUPTIBLE;
    add_wait_queue(wq, &wait); /* wq는 대기 큐 머리를 가리킴 */
    schedule();
    remove_wait_queue(wq, &wait);
}
```
- sleep_on()은 task를 TASK_UNINTERRUPTIBLE 로 설정하고 이를 지정한 대기 큐에 삽입(add_wait_queue)합니다.
- 그런 다음 스케줄러를 호출(schedule)하여 다른 process의 실행을 재개합니다.

### 프로세스 깨우기
```
void wake_up(wait_queue_head_t *q)
{
    struct list_head *tmp;
    wait_queue_t *curr

    list_for_each(tmp, &q->task_list) {
        curr = list_entry(tmp, wait_queue_t, task_list);
        if (curr->func(curr, 
            TASK_INTERRUPTIBLE|TASK_UNINTERRUPTIBLE,
             0, NULL) && curr->flags)
            break;
    }
}
```
- wake_up()에 의해 task(해당 process)가 깨어나게 되면 스케줄러는 sleep_on()에서 실행을 재개 하여 process를 대기 큐에서 제거(remove_wait_queue)합니다.

# `wait_event_interruptible()` 함수에 대하여

**프로세스가 INTERRUPTIBLE 상태로 변경되는 가장 대표적인 함수는 wait_event_interruptible() 함수입니다.**

## wait queue 전체 흐름도
보통 `wait_event_interruptible()` 함수는 `wake_up_interruptible()` 함수와 함께 사용한다.

- 1단계: wait queue을 기다림 설정
   + wait event를 기다리도록 `wait_event_interruptible()`를 호출
   + `state == 0`과 같은 조건을 만족할 때 까지 wait queue 이벤트를 기다림
   + 이 때 프로세스는 TASK_INTERRUPTIBLE 상태에 진입하여 BLOCK 상태가 됨.
- 2단계: wait queue event를 트리거
   + wait queue event를 트리거해서 wait queue 이벤트를 등록하고 휴면에 진입한 프로세스를 깨움
   + `wake_up()` 함수를 사용


이렇게 wait queue에 대한 흐름도를 정리했으니 `wait_event_interruptible()` 함수를 호출하면 어떻게 프로세스가 `TASK_INTERRUPTIBLE` 상태로 변경되는지 알아봅시다.

wait_event_interruptible() 함수의 수행 과정
1. 휴면에 진입할 수 있는 조건인지 체크한 후 `__wait_event_interruptible()` 함수를 호출
2. `__wait_event_interruptible()` 함수 내에서 `___wait_event()` 함수를 호출
   + ___wait_event() 함수 동작은 크게 3단계로 분류할 수 있습니다.
       + 1단계: 프로세스 상태를 `TASK_INTERRUPTIBLE` 상태로 변경
            + prepare_to_wait_event() 함수를 호출해서 프로세스 상태를 TASK_INTERRUPTIBLE 로 변경
       + 2단계: 스케줄링 실행
            + schedule() 함수를 호출해서 태스크 스위칭을 실행
       + 3단계: 깨어나서 `__wait_event()` 함수 실행 종료
            + `wait_event_interruptible`과 페어로 `wake_up_interruptible` 함수가 호출됐을 때 프로세스는 다시 실행을 재개합니다.
            + `finish_wait()` 함수 호출로 프로세스 상태를 다시 `TASK_RUNNING` 상태로 변경하고 wait queue 구조체 정보를 갱신한 후 `__wait_event()` 함수 실행을 마무리

### __wait_event

```
1 #define ___wait_event(wq_head, condition, state, exclusive, ret, cmd)		
2 ({										
3	__label__ __out;							
4	struct wait_queue_entry __wq_entry;					
5	long __ret = ret;	/* explicit shadow */				
6										
7	init_wait_entry(&__wq_entry, exclusive ? WQ_FLAG_EXCLUSIVE : 0);	
8	for (;;) {								
9		long __int = prepare_to_wait_event(&wq_head, &__wq_entry, state);
10										
11		if (condition)							
12			break;							
13										
14		if (___wait_is_interruptible(state) && __int) {			
15			__ret = __int;						
16			goto __out;						
17		}								
18										
19		cmd;								
20	}									
21	finish_wait(&wq_head, &__wq_entry);					
22 __out:	__ret;								
23 })
```

- `prepare_to_wait_event()` 함수를 호출하면 wait queue에 등록을 하고 프로세스를 `TASK_INTERRUPTIBLE` 상태로 변경합니다.
- `cmd`를 실행하면 schedule() 함수를 호출해서 스케줄링됩니다.
    + 3번째 줄 코드를 보면 6번째 인자로 `schedule()` 함수를 지정하는데 `__wait_event()` 함수 마지막 인자인 `cmd`가 이를 전달 받습니다. 따라서 `cmd` 코드를 실행하면 `schedule()` 함수가 호출되는 것입니다.
- `wake_up_interruptible()` 함수를 호출하면 wait queue를 등록한 프로세스가 깨어나 다시 실행을 재개하여 9번째 줄 코드를 실행합니다.
- `wait_event_interruptible` 함수 두 번째 인자는 condition인데 condition이 true이면 for (;;) 문을 벗어나 21번째 줄 코드를 실행합니다.


### prepare_to_wait_event()

```
1 long prepare_to_wait_event(struct wait_queue_head *wq_head, struct wait_queue_entry *wq_entry, int state)
2 {
3	unsigned long flags;
4	long ret = 0;
5
6	spin_lock_irqsave(&wq_head->lock, flags);
7	if (unlikely(signal_pending_state(state, current))) {
8		list_del_init(&wq_entry->entry);
9		ret = -ERESTARTSYS;
10	} else {
11		if (list_empty(&wq_entry->entry)) {
12			if (wq_entry->flags & WQ_FLAG_EXCLUSIVE)
13				__add_wait_queue_entry_tail(wq_head, wq_entry);
14			else
15				__add_wait_queue(wq_head, wq_entry);
16		}
17		set_current_state(state);
18	}
19	spin_unlock_irqrestore(&wq_head->lock, flags);
20
21	return ret;
22 }
```

- `signal_pending_state(state, current)`
   + 프로세스가 시그널 팬딩 상태일 때 실행하는 코드입니다.
   + 프로세스에게 시그널을 전달할 때 current->pending_signal 필드에 링크드 리스트를 등록합니다.
- 11~18번째 줄 코드는 시그널 팬딩 상태가 아니면 실행합니다.
- 11~16번째 줄 코드는 wait queue 연결 리스트 상태에 따라 wait queue 연결 리스트를 등록합니다.
- 17번째 줄 코드를 보면 드디어 프로세스를 `TASK_INTERRUPTIBLE` 상태로 변경합니다.

### finish_wait()
```
1 void finish_wait(struct wait_queue_head *wq_head, struct wait_queue_entry *wq_entry)
2 {
3	unsigned long flags;
4
5	__set_current_state(TASK_RUNNING);
6
7	if (!list_empty_careful(&wq_entry->entry)) {
8		spin_lock_irqsave(&wq_head->lock, flags);
9		list_del_init(&wq_entry->entry);
10		spin_unlock_irqrestore(&wq_head->lock, flags);
11	}
12 }
```

- `__set_current_state(TASK_RUNNING)`: 프로세스 상태를 다시 TASK_RUNNING 상태로 변경합니다.
- 다음 7~11번째 줄 코드는 wait queue 연결 리스트 자료 구조를 변경합니다.


# 중요: add_wait_queue() & remove_wait_queue() & schedule()

> **wait queue란?**
> 어떤 일이 발생할 때 깨어날 task(process)를 저장해두기 위한 queue
> 동일한 커널 함수(코드)가 여러 task에 의해 실행될 수 있는 상황에서 어떤 조건을 만족할 때까지 여러 개의 task를 BLOCK 하였다가 조건 발생시(signal)에 task를 실행하기 위해서 사용한다.

- A와 B 두 개의 프로세스가 있다고 하자.
- A에서 `schedule()`을 호출하면 B로 컨트롤이 넘어간다.
- 이 때 B에서 A에 필요한 어떠한 조건이 만족되면 A를 다시 BLOCK -> READY(TASK_RUNNING)으로 만들기 위해서 wait queue를 사용한다.
- A에서 `schedule()`을 호출하기 전에 자신을 깨울 수 있는 조건(ex: TASK_INTERRUPTIBLE)을 설정하고 wait queue에 자신을 추가한다.
- `schedule()`을 통해 컨트롤을 B로 넘김
- B의 코드 실행 중 A가 깨어날 조건(ex: interrupt)이 발생되면 관련 함수(코드)가 실행되고 그 곳에서 `wake_up_xx()`함수(위에 정리된 wake_up_xx 함수들 확인)를 호출하여 wait queue의 해당 task를 깨운다. (TASK_RUNNING으로 변경)
- A가 깨어나면 A가 멈춰있던 시점인 `schedule()` 이후의 코드들이 이어서 실행 된다.
- **주의**: A의 `schedule()` 아래에서 `remove_wait_queue()`를 호출하여 프로세스 본인 스스로가 스스로를 wait queue에서 제거해야 한다.
- `add_wait_queue()`, `remove_wait_queue()`, `wake_up_xxx()`에 인자로 전달되면 wait queue는 동일한 instance여야 한다.

#### wait를 하는 함수의 예시
```
DECLARE_WAITQUEUE(wait, current);
add_wait_queue(wq_head, &wait);
set_current_state(TASK_INTERRUPTIBLE_;
schedule_timeout(timeout);
current->state = TASK_RUNNING;
remove_wait_queue(wq_head, &wait);
```
#### (위의 경우에 대응되는) wait를 깨우는 함수의 예시
```
wake_up_interruptible(wq_head);
```




----

## 추가 관련 함수들

### `list_for_each_entry()`와 `list_for_each_entry_safe()`의 차이점
- list_for_each_entry() 함수는 리스트를 순회하다가 리스트를 지우면 리스트 순회를 멈춥니다.
- 대신 list_for_each_entry_safe() 함수는 리스트 멤버를 지워도 계속 순회합니다.

### DEFINE_WAIT
```
#define DEFINE_WAIT_FUNC(name, function)					
	struct wait_queue_entry name = {					
		.private	= current,					
		.func		= function,					
		.entry		= LIST_HEAD_INIT((name).entry),			
	}

#define DEFINE_WAIT(name) DEFINE_WAIT_FUNC(name, autoremove_wake_function)
```
- wait_queue_t 변수를 선언
- 이 변수를 현재 CPU에서 돌고 있는 프로세스의 디스크립터와 autoremove_wake_function() 함수의 주소로 초기화


----

> **For More Info**
> - http://egloos.zum.com/furmuwon/v/11094552
> - [wait.h](https://elixir.bootlin.com/linux/v4.12.12/source/include/linux/wait.h#L44)
> - [About mutex](http://www.test104.com/kr/tech/2224.html)
> - [Blocking IO](https://codebank.tistory.com/45)
> - [대기 상태 프로세스를 실행하는 법](https://moldd.tistory.com/entry/%ED%94%84%EB%A1%9C%EC%84%B8%EC%8A%A4-%EC%8A%A4%EC%BC%80%EC%A4%84%EB%A7%814-%EC%9D%B4%EB%B2%A4%ED%8A%B8-%EB%8C%80%EA%B8%B0)
> - [wait_event_interruptible()](http://egloos.zum.com/rousalome/v/9989042)
> - [중요: add_wait_queue(), remove_wait_queue(), schedule()](https://emca.tistory.com/329)
> - http://egloos.zum.com/rousalome/v/9982977