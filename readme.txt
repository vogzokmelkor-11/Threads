

## **Step 1: Understanding pthread_create()**

First, let's open the terminal and check the manual page:

```bash
man pthread_create
```

**What is pthread_create()?**

`pthread_create()` is a function that **creates a new thread** in your program. Think of threads as lightweight processes that can run concurrently within the same program.

**Function signature:**
```c
int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
                   void *(*start_routine) (void *), void *arg);
```

**Parameters:**
- `thread`: Pointer to a pthread_t variable that will store the thread ID
- `attr`: Thread attributes (NULL for default)
- `start_routine`: The function that the new thread will execute
- `arg`: Argument to pass to the start_routine

**Use:** Creates concurrent execution paths in your program to improve performance and responsiveness.

---

## **Step 2: Understanding pthread_join()**

```bash
man pthread_join
```

**What is pthread_join()?**

`pthread_join()` is a function that **waits for a thread to finish** its execution.

**Function signature:**
```c
int pthread_join(pthread_t thread, void **retval);
```

**Parameters:**
- `thread`: The thread ID to wait for
- `retval`: Pointer to store the thread's return value (can be NULL)

**Use:** Ensures the main program waits for threads to complete before continuing. This is crucial for synchronization and getting results from threads.

---

## **Step 3: The Sequential Program**

Let's create and test the initial program:

### **3a. Create the file:**

```bash
nano sum_program.c
```

Paste the code:

```c
#include <stdio.h>
#include <stdlib.h>

long long sum = 0;

void sum_runner(void* arg)
{
    long long *limit_ptr = arg; 
    long long limit = *limit_ptr;
    for (long long i = 0; i <= limit; i++)
    {
        sum += i;
    }
}

int main(int argc, char **argv) {
    if(argc < 2)
    {
        printf("Usage: %s <num>\n", argv[0]);
        exit(-1);
    }
    long long limit = atoll(argv[1]); 
    sum_runner(&limit); 
    printf("Sum is %lld\n", sum); 
    return 0;
}
```

**What does this program do?**
- Takes a number `n` as command-line argument
- Calculates the sum of all integers from 0 to n (0+1+2+...+n)
- Uses a simple loop to add each number to a global variable `sum`
- **Note:** This is a SEQUENTIAL program (no threads yet)

Save and exit (Ctrl+X, then Y, then Enter)

### **Compile the program:**

```bash
gcc -o sum_program sum_program.c
```

---

## **3b. Test with different inputs and measure time:**

Use the `time` command to measure execution time:

```bash
time ./sum_program 10000
```

Let me show you what to expect for each input:

```bash
# Test case i
time ./sum_program 10000

# Test case ii
time ./sum_program 1000000

# Test case iii
time ./sum_program 100000000

# Test case iv
time ./sum_program 1000000000

# Test case v
time ./sum_program 10000000000
```

**Expected observations:**
- As the number increases, execution time increases significantly
- For larger numbers (especially 10000000000), the program will take a LONG time
- The program is unresponsive during execution (you can't do anything else)

**Note down the "real" time from each output for your report.**

---

## **3c & 3d. Improving with Pthreads - Multithreaded Version**

**How to increase responsiveness?**
- Split the work among **multiple threads**
- Each thread calculates a portion of the sum
- Threads run concurrently, reducing total time

### **Here's the improved multithreaded version:**

```bash
nano sum_threaded.c
```

```c
#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>

long long sum = 0;
pthread_mutex_t sum_mutex;  // To protect shared variable

typedef struct {
    long long start;
    long long end;
} ThreadArgs;

void* sum_runner(void* arg)
{
    ThreadArgs *args = (ThreadArgs*) arg;
    long long local_sum = 0;
    
    // Calculate partial sum locally (no race condition)
    for (long long i = args->start; i <= args->end; i++)
    {
        local_sum += i;
    }
    
    // Lock, update global sum, unlock
    pthread_mutex_lock(&sum_mutex);
    sum += local_sum;
    pthread_mutex_unlock(&sum_mutex);
    
    free(args);
    return NULL;
}

int main(int argc, char **argv) {
    if(argc < 2)
    {
        printf("Usage: %s <num> [num_threads]\n", argv[0]);
        exit(-1);
    }
    
    long long limit = atoll(argv[1]);
    int num_threads = (argc >= 3) ? atoi(argv[2]) : 4;  // Default 4 threads
    
    pthread_t threads[num_threads];
    pthread_mutex_init(&sum_mutex, NULL);
    
    long long chunk_size = (limit + 1) / num_threads;
    
    // Create threads
    for (int i = 0; i < num_threads; i++) {
        ThreadArgs *args = malloc(sizeof(ThreadArgs));
        args->start = i * chunk_size;
        args->end = (i == num_threads - 1) ? limit : (i + 1) * chunk_size - 1;
        
        pthread_create(&threads[i], NULL, sum_runner, args);
    }
    
    // Wait for all threads to finish
    for (int i = 0; i < num_threads; i++) {
        pthread_join(threads[i], NULL);
    }
    
    pthread_mutex_destroy(&sum_mutex);
    printf("Sum is %lld\n", sum);
    return 0;
}
```

**Compile with pthread library:**

```bash
gcc -o sum_threaded sum_threaded.c -lpthread
```

**Test it:**

```bash
time ./sum_threaded 1000000000 4
```

**Key improvements explained:**
1. **Multiple threads**: Work is divided among threads
2. **Mutex**: Protects the shared `sum` variable from race conditions
3. **Local sum**: Each thread calculates locally first, then adds to global sum once
4. **pthread_join()**: Ensures all threads finish before printing result

---

## **3e. Analyzing the output for large numbers**

For `./sum_program 10000000000`, you might notice:

**The output might be INCORRECT!**

**Why?**
- The mathematical formula for sum of 0 to n is: **n × (n+1) / 2**
- For n=10000000000: Sum = 50000000005000000000
- But `long long` can only hold values up to ~9.2 × 10^18
- This causes **integer overflow**, giving incorrect results

---

## **Step 4: Understanding pthread_join()**

Now, modify your threaded program by commenting out the pthread_join() calls:

```c
// for (int i = 0; i < num_threads; i++) {
//     pthread_join(threads[i], NULL);
// }
```

**Recompile and run:**

```bash
gcc -o sum_threaded sum_threaded.c -lpthread
./sum_threaded 1000000
```

**What happens?**
- The program prints the result **before threads finish**
- You'll get **0** or an incorrect partial sum
- The main thread exits while worker threads are still running

**Why do we need pthread_join()?**
1. **Synchronization**: Ensures threads complete before main continues
2. **Get results**: Threads haven't finished calculating when we try to print
3. **Resource cleanup**: Prevents zombie threads
4. **Data integrity**: Ensures all work is done before using results

---








## **Step 1: Understanding pthread_create()**

First, let's open the terminal and check the manual page:

```bash
man pthread_create
```

**What is pthread_create()?**

`pthread_create()` is a function that **creates a new thread** in your program. Think of threads as lightweight processes that can run concurrently within the same program.

**Function signature:**
```c
int pthread_create(pthread_t *thread, const pthread_attr_t *attr,
                   void *(*start_routine) (void *), void *arg);
```

**Parameters:**
- `thread`: Pointer to a pthread_t variable that will store the thread ID
- `attr`: Thread attributes (NULL for default)
- `start_routine`: The function that the new thread will execute
- `arg`: Argument to pass to the start_routine

**Use:** Creates concurrent execution paths in your program to improve performance and responsiveness.

---

## **Step 2: Understanding pthread_join()**

```bash
man pthread_join
```

**What is pthread_join()?**

`pthread_join()` is a function that **waits for a thread to finish** its execution.

**Function signature:**
```c
int pthread_join(pthread_t thread, void **retval);
```

**Parameters:**
- `thread`: The thread ID to wait for
- `retval`: Pointer to store the thread's return value (can be NULL)

**Use:** Ensures the main program waits for threads to complete before continuing. This is crucial for synchronization and getting results from threads.

---

## **Step 3: The Sequential Program**

Let's create and test the initial program:

### **3a. Create the file:**

```bash
nano sum_program.c
```

Paste the code:

```c
#include <stdio.h>
#include <stdlib.h>

long long sum = 0;

void sum_runner(void* arg)
{
    long long *limit_ptr = arg; 
    long long limit = *limit_ptr;
    for (long long i = 0; i <= limit; i++)
    {
        sum += i;
    }
}

int main(int argc, char **argv) {
    if(argc < 2)
    {
        printf("Usage: %s <num>\n", argv[0]);
        exit(-1);
    }
    long long limit = atoll(argv[1]); 
    sum_runner(&limit); 
    printf("Sum is %lld\n", sum); 
    return 0;
}
```

**What does this program do?**
- Takes a number `n` as command-line argument
- Calculates the sum of all integers from 0 to n (0+1+2+...+n)
- Uses a simple loop to add each number to a global variable `sum`
- **Note:** This is a SEQUENTIAL program (no threads yet)

Save and exit (Ctrl+X, then Y, then Enter)

### **Compile the program:**

```bash
gcc -o sum_program sum_program.c
```

---

## **3b. Test with different inputs and measure time:**

Use the `time` command to measure execution time:

```bash
time ./sum_program 10000
```

Let me show you what to expect for each input:

```bash
# Test case i
time ./sum_program 10000

# Test case ii
time ./sum_program 1000000

# Test case iii
time ./sum_program 100000000

# Test case iv
time ./sum_program 1000000000

# Test case v
time ./sum_program 10000000000
```

**Expected observations:**
- As the number increases, execution time increases significantly
- For larger numbers (especially 10000000000), the program will take a LONG time
- The program is unresponsive during execution (you can't do anything else)

**Note down the "real" time from each output for your report.**

---

## **3c & 3d. Improving with Pthreads - Multithreaded Version**

**How to increase responsiveness?**
- Split the work among **multiple threads**
- Each thread calculates a portion of the sum
- Threads run concurrently, reducing total time

### **Here's the improved multithreaded version:**

```bash
nano sum_threaded.c
```

```c
#include <stdio.h>
#include <stdlib.h>
#include <pthread.h>

long long sum = 0;
pthread_mutex_t sum_mutex;  // To protect shared variable

typedef struct {
    long long start;
    long long end;
} ThreadArgs;

void* sum_runner(void* arg)
{
    ThreadArgs *args = (ThreadArgs*) arg;
    long long local_sum = 0;
    
    // Calculate partial sum locally (no race condition)
    for (long long i = args->start; i <= args->end; i++)
    {
        local_sum += i;
    }
    
    // Lock, update global sum, unlock
    pthread_mutex_lock(&sum_mutex);
    sum += local_sum;
    pthread_mutex_unlock(&sum_mutex);
    
    free(args);
    return NULL;
}

int main(int argc, char **argv) {
    if(argc < 2)
    {
        printf("Usage: %s <num> [num_threads]\n", argv[0]);
        exit(-1);
    }
    
    long long limit = atoll(argv[1]);
    int num_threads = (argc >= 3) ? atoi(argv[2]) : 4;  // Default 4 threads
    
    pthread_t threads[num_threads];
    pthread_mutex_init(&sum_mutex, NULL);
    
    long long chunk_size = (limit + 1) / num_threads;
    
    // Create threads
    for (int i = 0; i < num_threads; i++) {
        ThreadArgs *args = malloc(sizeof(ThreadArgs));
        args->start = i * chunk_size;
        args->end = (i == num_threads - 1) ? limit : (i + 1) * chunk_size - 1;
        
        pthread_create(&threads[i], NULL, sum_runner, args);
    }
    
    // Wait for all threads to finish
    for (int i = 0; i < num_threads; i++) {
        pthread_join(threads[i], NULL);
    }
    
    pthread_mutex_destroy(&sum_mutex);
    printf("Sum is %lld\n", sum);
    return 0;
}
```

**Compile with pthread library:**

```bash
gcc -o sum_threaded sum_threaded.c -lpthread
```

**Test it:**

```bash
time ./sum_threaded 1000000000 4
```

**Key improvements explained:**
1. **Multiple threads**: Work is divided among threads
2. **Mutex**: Protects the shared `sum` variable from race conditions
3. **Local sum**: Each thread calculates locally first, then adds to global sum once
4. **pthread_join()**: Ensures all threads finish before printing result

---

## **3e. Analyzing the output for large numbers**

For `./sum_program 10000000000`, you might notice:

**The output might be INCORRECT!**

**Why?**
- The mathematical formula for sum of 0 to n is: **n × (n+1) / 2**
- For n=10000000000: Sum = 50000000005000000000
- But `long long` can only hold values up to ~9.2 × 10^18
- This causes **integer overflow**, giving incorrect results

---

## **Step 4: Understanding pthread_join()**

Now, modify your threaded program by commenting out the pthread_join() calls:

```c
// for (int i = 0; i < num_threads; i++) {
//     pthread_join(threads[i], NULL);
// }
```

**Recompile and run:**

```bash
gcc -o sum_threaded sum_threaded.c -lpthread
./sum_threaded 1000000
```

**What happens?**
- The program prints the result **before threads finish**
- You'll get **0** or an incorrect partial sum
- The main thread exits while worker threads are still running

**Why do we need pthread_join()?**
1. **Synchronization**: Ensures threads complete before main continues
2. **Get results**: Threads haven't finished calculating when we try to print
3. **Resource cleanup**: Prevents zombie threads
4. **Data integrity**: Ensures all work is done before using results

---

