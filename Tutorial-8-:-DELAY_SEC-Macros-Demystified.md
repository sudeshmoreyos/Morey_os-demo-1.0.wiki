[Home](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki) [<<Prev](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-7-:-LiquidCrystal-library) 8 [Next>>](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-9-:-delay_blocking-library)

In this tutorial, we will explore the **DELAY_SEC()** and **DELAY_SEC_PRECISE()** macros in more detail.

# 1. Morey_os Pre-Built Macros

Macros in the C language are preprocessor directives that are expanded into code before compilation. By convention, all pre-built **Morey_os** macros are written in uppercase letters. Macros help make **Morey_os** code more readable and hide complex code blocks from the user. Some commonly used pre-built **Morey_os** macros are:

* **TASK_CREATE**
* **TASK_AUTOSTART**
* **TASK_RUN**
* **BEGIN**
* **END**
* **DELAY_SEC**
* **DELAY_SEC_PRECISE**

The **TASK_CREATE** macro is used to create a task.  
**TASK_AUTOSTART** automatically starts a task at boot time.  
**TASK_RUN** defines the runtime operation of a task.  
**BEGIN** initializes the code inside a task after variable declarations, while  
**END** marks the end of a task.  

The **DELAY_SEC** macro provides a delay in seconds with a resolution of **0.001 second**.  
**DELAY_SEC_PRECISE** is similar to **DELAY_SEC**, with the only difference being that the delay generated is more precise and synchronized.

# 2. Task switching in Morey_os

**Morey_os** is based on cooperative threads. A thread here means a task in **Morey_os** that runs independently of other tasks. By creating multiple tasks, we can implement multi-tasking in our code. However, in practice, most embedded controllers have only a single CPU core, so they cannot execute multiple tasks truly in parallel. Instead, they switch between different tasks so quickly that it creates the illusion of multi-tasking.

This task switching can be implemented using either **cooperative threads** or **pre-emptive threads**. In a cooperative thread model, a task must voluntarily return control back to the OS. The OS itself cannot take control away from a running task. In contrast, a pre-emptive thread model allows the OS to take control back from a task without asking. Compared to cooperative threads, pre-emptive threads offer several advantages. However, they are more complex to implement and require a larger memory footprint. Therefore, **Morey_os** currently implements cooperative threads to keep the memory footprint as small as possible.

This multi-tasking functionality is provided by the **Morey_os Kernel**, which is based on a modified and trimmed-down version of the popular **Contiki Operating System**. This allows **Morey_os** to run even on controllers with as little as **8 KB Flash** and **1 KB RAM**. Let us now understand how task switching is implemented in **Morey_os**. Assume we have two independent tasks implementing simple LED blinking.

---

**Task-1 :**

```c
TASK_RUN(led1)
{
    BEGIN();

    while(1)
    {
        Digital.write(pin13,HIGH);
        DELAY_SEC(1);

        Digital.write(pin13,LOW);
        DELAY_SEC(1);
    }

    END();
}
```

**Task-2 :**

```c
TASK_RUN(led2)
{
    BEGIN();

    while(1)
    {
        Digital.write(pin12,HIGH);
        DELAY_SEC(0.1);

        Digital.write(pin12,LOW);
        DELAY_SEC(0.1);
    }

    END();
}
```

---

Assuming LEDs are connected to both **pin12** and **pin13** of an **Arduino Uno**, **Task-1** blinks the LED connected to **pin13** with a delay of **1 second**, while **Task-2** blinks the LED connected to **pin12** with a delay of **0.1 second**.

Since both LEDs blink simultaneously, it appears as though both tasks are running in parallel. In reality, **Morey_os** implements multi-tasking using the following sequence of operations:

1. Controller/Board powers up.
2. The **setup()** function runs.
3. The OS initializes itself.
4. **Task-1** is initialized until the **BEGIN()** macro (typically variables are initialized).
5. The **BEGIN()** macro returns control back to the OS.
6. **Task-2** is initialized until the **BEGIN()** macro (typically variables are initialized).
7. The **BEGIN()** macro returns control back to the OS.
8. **Task-1** enters the **while(1)** loop and sets **pin13** HIGH.
9. The **DELAY_SEC(1)** macro schedules a delay of **1 second** in the OS scheduler and returns control back to the OS.
10. **Task-2** enters the **while(1)** loop and sets **pin12** HIGH.
11. The **DELAY_SEC(0.1)** macro schedules a delay of **0.1 second** in the OS scheduler and returns control back to the OS.
12. Assuming all the above steps complete in negligible time, the next task for the OS is to wake up **Task-2** after **0.1 second**.
13. Since the OS has no work to do until then, it goes to sleep.
14. After **0.1 second**, the OS wakes itself and then wakes up **Task-2**.
15. **Task-2** sets **pin12** LOW.
16. The **DELAY_SEC(0.1)** macro schedules another **0.1 second** delay and returns control back to the OS.
17. Since the OS has no work to do until the next scheduled event, it goes back to sleep.
18. After **0.1 second**, the OS wakes itself and then wakes up **Task-2**.
19. **Task-2** completes one iteration of the **while(1)** loop, returns to the beginning of the loop, and sets **pin12** HIGH again.
20. The **DELAY_SEC(0.1)** macro schedules another delay and returns control back to the OS.
21. This process repeats until **1 second** has elapsed.
22. After **1 second**, the OS must wake up both **Task-1** and **Task-2**.
23. Since **Task-1** was created first, it has higher priority than **Task-2**, so **Task-1** is executed first.
24. **Task-1** sets **pin13** LOW.
25. The **DELAY_SEC(1)** macro schedules another **1 second** delay and returns control back to the OS.
26. The OS wakes up **Task-2**.
27. **Task-2** sets **pin12** HIGH.
28. The **DELAY_SEC(0.1)** macro schedules another delay and returns control back to the OS.
29. The process continues until **2 seconds** have elapsed.
30. After **2 seconds**, the OS wakes up **Task-1** again.
31. **Task-1** completes one iteration of the **while(1)** loop, returns to the beginning of the loop, and sets **pin13** HIGH again.
32. The **DELAY_SEC(1)** macro schedules another **1 second** delay and returns control back to the OS.
33. Similarly, the process continues indefinitely.

All of the above steps can be visualized graphically in the diagram shown below:

<img width="796" alt="task-switching" src="https://user-images.githubusercontent.com/108395648/204542863-0355fdc4-12d0-4c8e-9608-273c246e863c.png">


# 3. Importance of DELAY_SEC Macros

So, as explained above, the **DELAY_SEC** macro has two critical responsibilities:

1. Schedule a delay for the desired time in seconds with a resolution of **0.001 second (1 millisecond)**.
2. Return control back to the OS so that it can service other tasks as well.

Therefore, if we accidentally forget to add a delay inside an infinite loop, that task will get stuck in the loop and will never return control back to the OS. Effectively, the code will hang.

To avoid this situation, **Morey_os** uses a **Watchdog Timer**. Depending on the controller, the watchdog timer is typically configured for **1 or 2 seconds**. This means that if the code remains stuck for more than **1 or 2 seconds**, the watchdog timer will reset the controller and restart the application. So, if your **Morey_os** application keeps restarting repeatedly, it is usually an indication that you have forgotten to add a **DELAY_SEC()** or **DELAY_SEC_PRECISE()** macro inside an infinite loop.

Please note that **DELAY_SEC** macros can only be used inside **TASK_RUN()** and nowhere else. They cannot be used inside normal functions or sub-functions. It is also very important to note that when adding a **DELAY_SEC()** or **DELAY_SEC_PRECISE()** macro inside an infinite loop, it must execute at least once during every loop iteration. Consider the example below:

---

```c
TASK_RUN(test)
{
    static x = 0;

    BEGIN();

    while(1)
    {
        if(x == 1)
        {
            // Do Something

            DELAY_SEC(1);
        }
    }

    END();
}
```

---

As you can see, the **DELAY_SEC()** macro is placed inside an **if** statement. The execution of the **if** block depends on the condition **x == 1**. If this condition is not satisfied, the code will never enter the **if** block, and therefore **DELAY_SEC()** will not execute during that loop iteration. As a result, the task may get stuck inside the infinite loop, and eventually the watchdog timer will reset the controller. A simple solution is shown below:

---

```c
TASK_RUN(test)
{
    static x = 0;

    BEGIN();

    while(1)
    {
        if(x == 1)
        {
            // Do Something

            DELAY_SEC(1);
        }

        DELAY_SEC(0.05);
    }

    END();
}
```

---

As shown above, we added **DELAY_SEC(0.05)**, which provides a delay of **50 milliseconds** during every loop iteration. Since this delay is guaranteed to execute every time the loop runs, the task will always return control back to the OS and the code will never get stuck inside the infinite loop. The **DELAY_SEC** macros support a minimum delay of **1 millisecond**. However, the exact delay is not guaranteed every time. Therefore, it is recommended not to use delays smaller than **50 milliseconds** when using **DELAY_SEC()** or **DELAY_SEC_PRECISE()** macros. 

# 4. DELAY_SEC vs DELAY_SEC_PRECISE

In this section, we will explore the difference between the **DELAY_SEC()** and **DELAY_SEC_PRECISE()** macros.

Let us take the example of **Task-1** discussed in the previous section. In this example, we are blinking an LED connected to **pin13** with a delay of one second. The code uses the **DELAY_SEC()** macro. Let us now see what happens if we replace it with **DELAY_SEC_PRECISE()**, as illustrated in the diagram below:

<img width="741" alt="delay_sec_precise" src="https://user-images.githubusercontent.com/108395648/204822143-152b5622-fc29-4526-a592-2fce3d1dfeaf.png">

As shown above, there are two code blocks. The left-side code block uses the **DELAY_SEC()** macro, while the right-side code block uses **DELAY_SEC_PRECISE()**. For the sake of explanation, let us assume that the **Digital.write()** function takes **1 millisecond** to set an output HIGH or LOW. (In practice, it takes much less time.) The timestamps shown in the diagram indicate the time after each line of code has been executed. Let us first understand the timestamps for **Task-1** using the **DELAY_SEC()** macro:

1. Task begins at **TIME = 0.000 sec**
2. It completes up to the **BEGIN()** macro at **TIME = 0.000 sec**
3. Sets **pin13** HIGH at **TIME = 0.001 sec**
4. Waits for **1 second**. Therefore, at the end of **DELAY_SEC(1)**, the timestamp is **TIME = 1.001 sec**
5. Sets **pin13** LOW at **TIME = 1.002 sec**
6. Waits for **1 second**. Therefore, at the end of **DELAY_SEC(1)**, the timestamp is **TIME = 2.002 sec**
7. The **while(1)** loop ends and execution returns to the beginning of the loop.
8. Sets **pin13** HIGH again at **TIME = 2.003 sec**
9. Waits for **1 second**. Therefore, at the end of **DELAY_SEC(1)**, the timestamp is **TIME = 3.003 sec**
10. Sets **pin13** LOW at **TIME = 3.004 sec**
11. Waits for **1 second**. Therefore, at the end of **DELAY_SEC(1)**, the timestamp is **TIME = 4.004 sec**
12. The process repeats.

As you can see, the execution time of **Digital.write()** gets added to the delay generated by **DELAY_SEC()**. In most applications this additional delay is very small, but over a long period of time it can accumulate and become noticeable.

Now let us understand the timestamps for **Task-1** using the **DELAY_SEC_PRECISE()** macro:

1. Task begins at **TIME = 0.000 sec**
2. It completes up to the **BEGIN()** macro at **TIME = 0.000 sec**
3. Sets **pin13** HIGH at **TIME = 0.001 sec**
4. Waits for **1 second**. Therefore, at the end of **DELAY_SEC_PRECISE(1)**, the timestamp is **TIME = 1.000 sec**
5. Sets **pin13** LOW at **TIME = 1.001 sec**
6. Waits for **1 second**. Therefore, at the end of **DELAY_SEC_PRECISE(1)**, the timestamp is **TIME = 2.000 sec**
7. The **while(1)** loop ends and execution returns to the beginning of the loop.
8. Sets **pin13** HIGH again at **TIME = 2.001 sec**
9. Waits for **1 second**. Therefore, at the end of **DELAY_SEC_PRECISE(1)**, the timestamp is **TIME = 3.000 sec**
10. Sets **pin13** LOW at **TIME = 3.001 sec**
11. Waits for **1 second**. Therefore, at the end of **DELAY_SEC_PRECISE(1)**, the timestamp is **TIME = 4.000 sec**
12. The process repeats.

As you can see, the execution time of **Digital.write()** is not added to the delay generated by **DELAY_SEC_PRECISE()**. The **DELAY_SEC_PRECISE()** macro takes into account the execution time of other code and automatically adjusts itself to maintain the exact delay interval from the previous **DELAY_SEC_PRECISE()** call. This is the primary advantage of **DELAY_SEC_PRECISE()** over **DELAY_SEC()**.

[Home](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki) [<<Prev](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-7-:-LiquidCrystal-library) 8 [Next>>](https://github.com/sudeshmoreyos/Morey_os-demo-1.0/wiki/Tutorial-9-:-delay_blocking-library)

