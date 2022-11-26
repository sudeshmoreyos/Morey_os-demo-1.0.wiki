In this tutorial we wil explore little bit more about DELAY_SEC() and DELAY_SEC_PRECISE() Macros. Macros in C language are basically preprocessor which are expanded to some code blocks. By convention all pre-built Macros in Morey_os are in Capital Letters only. Macros help Morey_os code look more readable and hide complex code block from the user. In a standard Morey_os code typical Morey_os Macros are : 

1. TASK_CREATE
2. TASK_AUTOSTART
3. TASK_RUN
4. BEGIN
5. END
6. DELAY_SEC
7. DELAY_SEC_PRECISE

TASK_CREATE Macro initializes a task, TASK_AUTOSTART auto-start a task at boot time, TASK_RUN declares the runtime operation of a task, BEGIN initializes the code inside a task after variable creation, END ends a task, DELAY_SEC gives delay in seconds with a resolution of 0.001 second and Finally DELAY_SEC_PRECISE is same as DELAY_SEC with only difference that delay it gives is precise and synchronized.

Morey_os is based on cooperative threads. Threads here means task in Morey_os which runs independently from other tasks. It means that by creating multiple tasks we can implement multi-tasking in our code. However in practice most embedded controller has only core, so they cannot implement multi-tasking. Rather they simply switch between different tasks so fast that we get the illusion of multi-tasking. This task switching can be done either by  Cooperative threads or pre-emptive thread. A cooperative thread must return its control to OS, OS itself cannot take control from the tasks. While Pre-emptive threads allow OS to take control back to itself without asking. Comparing both, Pre-emptive thread has advantage over cooperative thread but it is complex to implement and takes more memory footprint. Hence to begin with Morey_os currently implements cooperative threads to save memory footprint.This Multi-tasking functionality is provided by Morey_os kernel which is a modified trimmed down version of Popular Contiki Operating system, so that it can fit even in controller with minimum memory footprint of 8KB Flash and 1KB RAM.

Let us understand how this task switching is implemented in Morey_os. Let assume we have two independent tasks implementing simple LED blinking. 

Task-1 : 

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

Task-2 : 


TASK_RUN(led1)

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

Assuming LEDs are connected to both pin12 and pin13 of Arduino Uno, task-1 blinks LED at pin13 after very 1 second delay, while task-2 blinks LED at pin12 after every 0.1 second delay. Since both LEDs blinks simultaneously, we get an illusion that both tasks are running in parallel. In practice, Morey_os implements multi-tasking in following steps : 

1. Controller/Board power-ups
2. setup function runs
3. Task-1 is initialized till BEGIN macro ( typically variables are initialized )
4. Control is returned back to OS by BEGIN Macro
5. Task-2 is initialized till BEGIN macro ( typically variables are initialized )
6. Control is returned back to OS by BEGIN Macro
7. Task-1 enters while loop, sets pin13 as HIGH.
8. DELAY_SEC(1) Macro, schedules delay for 1 second in OS scheduler and returns back control to OS
9. Task-2 enters while loop, sets pin12 as HIGH.
10. DELAY_SEC(0.1) Macro, schedules delay for 0.1 second in OS scheduler and returns back control to OS
11. Assuming all the above steps completed in negligible time, Next task for OS is to wake up Task-2 after 0.1 seconds.
12. Since OS has no work to do till next 0.1 seconds it will go to sleep.
13. After 0.1 Seconds OS will wake up itself and then wakes up Task-2.
14. Task-2 sets pin12 LOW.
15. DELAY_SEC(0.1) Macro, schedules delay for 0.1 second in OS scheduler and returns back control to OS
16. Since OS has no work to do till next 0.1 seconds it will go to sleep again.
17. After 0.1 Seconds OS will wake up itself and then wakes up Task-2.
18. Task-2 complete one loop of While(1) and goes back to start of the loop. Again sets pin12 HIGH.
19. DELAY_SEC(0.1) Macro, schedules delay for 0.1 second in OS scheduler and returns back control to OS
20. Process is repeated till 1 Second completes.
21. After 1 seconds OS has to wake up both Task-1 and Task-2. Since Task-1 is created first it has higher priority over Task-2, hence task-1 will wake up first.
22. Task-1 sets pin13 LOW.
23. DELAY_SEC(1) Macro, schedules delay for 1 second in OS scheduler and returns back control to OS
24. OS wakes up Task-2.
25. Task-2 sets pin12 HIGH.
26. DELAY_SEC(0.1) Macro, schedules delay for 0.1 second in OS scheduler and returns back control to OS
27. Similarly Process continues.

So as explained above DELAY_SEC macro does two critical things to do: 

1. Schedules delay for desired time in seconds with 0.001 sec or 1 millisecond resolution.
2. Return control to OS so that it can service other tasks as well.

So if by mistake we forget to add a delay inside an infinite loop, that task will stuck in that infinite loop and will never return control to OS. Effectively code will hung. To avoid this hung state Morey_os takes help of Watchdog timer. Based on controller, watchdog timer is sets for 1 or 2 seconds. Which means if code is hung for more than 1 or 2 seconds, watchdog will reset the controller and it will restart. So if in case your Morey_os code restarts again and again, that means you have forgot to add DELAY_SEC or DELAY_SEC_PRECISE macro inside an infinite loop.

It is also very important to note that while adding DELAY_SEC or DELAY_SEC_PRECISE macro inside an infinite loop, it must run at least once every loop run. Lets take an example code below : 

TASK_RUN(test)
{

static x = 0;

BEGIN();

while(1)

{

if(x==1)

{

// Do Something

DELAY_SEC(1);

}

}

END();

}

Now as you can see in above code, we did add DELAY_SEC macro but inside an if statement. if statement works on condition here which is x == 1. if this condition is not satisfied code will not enter if block, effectively DELAY_SEC macro wont run in every loop run. As a result at times code will stuck in infinite loop and controller will restart after watchdog expires. A simple solution to it is as follows : 

TASK_RUN(test)
{

static x = 0;

BEGIN();

while(1)

{

if(x==1)

{

// Do Something

DELAY_SEC(1);

}

DELAY_SEC(0.05);

}

END();

}

So as shown above we added DELAY_SEC(0.05) which gives delay of 50 milli second in each loop. And this DELAY_SEC macro will always run in every loop run. So our code will never stuck in infinite loop.

