# fifth_mini_exercise
This is my fifth mini exercise in the Advanced System Programming Course!

# Tasks explanations
## Task 3
The result is 10816 because inside the computer, the `bar` looks like a single operation, but in fact, inside the computer, it is executed in 3 stages:
1. Reading the value from the memory
2. Incrementing the value by 1
3. Writing back to the memory

Therefore, 2 threads may read the same value of `bar` at the same time, which means they read the same value. Afterwards, each of them will increment `bar`'s value by 1 independently and write it back to memory. As a result, `bar`'s value will only be increased by 1, since it was increased twice in 2 different threads simultaneously.
## Task 4
The `synchronized` modifier is a special modifier in Java that allows only a single thread to enter a function at any moment. Therefore, in contrast to the code from the previous task, where multiple threads were able to enter into the `baz` function, in this task, only one thread can enter the `baz` function, and because of that, all the threads enter the function one by one, which allows executing a correct incrementation. Thus, the printed result is `20000`.
## Task 5
The output after updating the code is also `20000` because the revised code does the same thing as the previous code, but in a slightly different way. In task 4, the `synchronized` modifier affected the entire function. On the contrary, in task 5 the `synchronized` modifier affects only the code inside its brackets, which is called a critical section.
## Task 6
