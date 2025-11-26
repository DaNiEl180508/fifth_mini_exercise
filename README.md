# fifth_mini_exercise
This is my fifth mini exercise in the Advanced System Programming Course!

# Tasks explanations
## Task 3
The result is 10816 because inside the computer, the `bar` looks like a single operation, but in fact, inside the computer, it is executed in 3 stages:
1. Reading the value from the memory
2. Incrementing the value by 1
3. Writing back to the memory

Therefore, 2 threads may read the same value of `bar` at the same time, which means they read the same value. Afterwards, each of them will increment `bar`'s value by 1 independently and write it back to memory. As a result, `bar`'s value will only be increased by 1, since it was increased twice in 2 different threads simultaneously.
