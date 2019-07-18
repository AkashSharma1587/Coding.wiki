# Concurrency
## Java classes
* **CountDownLatch** 
1. It is a synchronisation tool
2. Makes threads wait until a certain operations complete in other thread(s).
3. counter is initiatized with a certain value, and other threads wait for it become ZERO.
4. Once counter becomes ZERO, all waiting threads are released.
5. This is one-shot process. counter is NOT RESET.
6. _Sample Usage_:
   A Driver class and set of Worker threads. Idea is to resist Workers until Driver is ready, and to resist Driver to proceed until workers have completed.

* **CyclicBarrier**
1. Same as CountDownLatch, except that counter is RESET everytime

* **Runnable**
* AbstractQueueSynchronizer




# Coding


