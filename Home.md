I/O bound v/s CPU bound(described in terms of python)

## **Concurrency:**
* simultaneous occurring
* (task, thread, process)----different terms for same concurrency(why it is so?)
* Threading and asyncio both run on a single processor and therefore only run one at a time.
* They just cleverly find ways to take turns to speed up the overall process. Even though they don’t run different trains of thought     simultaneously, we still call this concurrency.


### Threading(pre-emptive multitasking):-
OS actually knows about each and every threads and can interrupt it at any time to start running a different thread

### Asyncio(non-pre-emptive multitasking):-
The tasks must cooperate by announcing when they are ready to be switched out.

### Threading v/s Asyncio:
Asyncio always know where our task will be swapped out. It will not be swapped out in the middle of a Python statement unless that statement is marked.Opposite is the case with Threading.The operating system decides when to switch tasks external to Python.

## Parallelism(Multiprocessing):-
Using multiple CPUs



 ### Concurrency can make big difference to CPU bound and I/O bound problems
#### I/O Bound
* I/O-bound problems cause our program to slow down because it frequently must wait for input/output (I/O) from some external resource.(exampe:- browser)
* Speeding it up involves overlapping the times spent waiting for these external resources.(can be done be synchronous call, threading, asyncio, multiprocessing)

#### CPU Bound 
* our program spends most of its time doing CPU operations.
* Speeding it up involves finding ways to do more computations in the same amount of time.(can be done be synchronous call, threading, asyncio, multiprocessing)

#### Memory Bound
 * the rate at which a our program progresses is limited by the amount memory available and the speed of that memory access.

#### Cache Bound
* the rate at which a our program progresses is limited by the amount and speed of the cache available

In general -
I/O Bound would be slower than Memory Bound would be slower than Cache Bound would be slower than CPU Bound.

still we choose I/O bound over CPU bound in backend because of the following reasons:-
* database calls are asynchronous
* CPU costs more while buying server(production environment)
