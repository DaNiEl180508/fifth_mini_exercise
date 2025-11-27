# fifth_mini_exercise
This is my fifth mini exercise in the Advanced System Programming Course!

# Tasks explanations
## Task 3
The result is `10816` because inside the computer, the `bar` looks like a single operation, but in fact, inside the computer, it is executed in 3 stages:
1. Reading the value from the memory
2. Incrementing the value by 1
3. Writing back to the memory

Therefore, 2 threads may read the same value of `bar` at the same time, which means they read the same value. Afterwards, each of them will increment `bar`'s value by 1 independently and write it back to memory. As a result, some increments are lost because two threads can read the same value of bar at the same time and overwrite each other's changes. Therefore, the final value of `bar` is less than expected.
## Task 4
The `synchronized` modifier is a special Java modifier that allows only a single thread to enter a function at any moment. Therefore, in contrast to the code from the previous task, where multiple threads could enter the `baz` function, in this task, only one thread can enter the `baz` function. As a result, all the threads enter the function one by one, allowing correct incrementation. Thus, the printed result is `20000`.
## Task 5
The output after updating the code is also `20000` because the revised code does the same thing as the previous code, but in a slightly different way. In task 4, the `synchronized` modifier affected the entire function. On the contrary, in task 5, the `synchronized` modifier affects only the code inside its brackets, which is called a critical section.
## Task 6
The result of the code is `39063365 52`. The incorrect calculation is caused by the unsynchronized execution of the threads with the other threads. As a result, some threads execute on the same value, and therefore, the value is the same in each of them. Because every thread enters the function independently of the others, and thus the runtime is short, though the result might be wrong. In this case, like many others, we don't want to use `synchronized` because there are `10 * 10,000,000 = 100,000,000` calls to the `baz` function, and `synchronized` will cause the program to run very slowly, unlike this code, which ran only 52 milliseconds.
## Task 7
The output of the code is `100000000 6279`. In this code, the output is indeed `10 * 10,000,000 = 100,000,000` because all of the entries to the critical section in the `baz` function were done one by one, causing them to wait until the threads ahead of them are done. However, the running time is way longer than the runtime in the previous task (`6279 >> 52`), because each thread waited until it was its turn to enter the critical section.
