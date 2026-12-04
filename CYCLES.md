Step 0:
I started by reading the README to understand the project and what I was expected to accomplish. I wanted to see the condition of the existing program before making changes, so I ran the original tests. However, I encountered an error because Cargo was not installed in my GitHub Codespace. I consulted AI, which helped me identify that Rust was missing. I installed Rust using Rustup, verified that Cargo was working, and ran the tests again.

The original test results showed 10 passing tests, 7 failing tests, and 1 ignored test. I examined the failure messages and noticed several problems. One test showed that seven jobs costing 35 units each were dispatched, even though the maximum budget was 100. Their combined cost was 245 units. Other tests showed that jobs scheduled to arrive later were not being completed. I also noticed that the output repeatedly showed Worker 2 executing jobs one after another, making me question whether all eight workers were actually working in parallel.

I wasn't initially sure what was causing these problems, so I consulted AI to help me understand the failures. AI suggested investigating resource reservation, worker synchronization, and the manager's shutdown condition. This gave me a starting point for investigating the inherited code. I decided to examine these problems individually and understand why they occurred before attempting to fix them.



Step 1:
I examined CLIENT.md and src/solution.rs to understand how the job scheduler works. The service has a producer that submits jobs, a manager that decides which jobs to dispatch, and eight workers that execute them. I found that the original scheduler uses a VecDeque and follows FIFO scheduling, meaning the oldest job is considered first. However, the policy only checks the first waiting job, which can prevent smaller jobs from running when the first job does not fit the available capacity.

I also examined the resource reservation functions and noticed that CPU budget is reserved in on_start() instead of on_dispatch(). This does not follow the client's resource reservation requirements. Additionally, I investigated the worker synchronization and shutdown functions. The workers share a receiver protected by a Mutex, and the original implementation holds the receiver lock while processing a job. This can prevent other workers from receiving jobs during that time. The should_stop() function may also allow the manager to stop before the producer has finished submitting future jobs.

I learned that the original FIFO scheduling policy can cause head-of-line blocking. For example, if the first job costs 35 units but only 20 units are available, the scheduler cannot dispatch it. However, it also does not check the smaller jobs behind it that could fit. This causes available resources to go unused and can increase the total completion time. After comparing the implementation with CLIENT.md, I identified resource management, worker synchronization, shutdown behavior, and scheduling efficiency as the main areas that needed improvement.


2. Engagement – Cycle 1: Fixing the Existing Implementation
Attempt 1 – Fixing CPU Budget Reservation
After examining the original implementation, I decided to fix the resource reservation problem first. The original on_dispatch() function reserved a worker slot but did not reserve the job's CPU budget until on_start(). This allowed the scheduler to dispatch more expensive jobs than the available budget permitted.
I consulted AI to understand how the reservation should work. AI explained that the budget needed to be reserved when the job was dispatched rather than when execution started. I modified on_dispatch() to add the task's CPU cost to cpu_reserved and updated on_start() so it would no longer reserve the same budget twice. My first compilation attempt failed because I referenced t.cpu_cost while the function parameter was still named _t. Rust returned error E0425 because it could not find the variable t. I corrected the parameter name and compiled the project successfully.

Before the change, 10 tests passed and 7 failed. After the change, 14 tests passed and 3 failed. The tests involving expensive CPU jobs, budget waiting, invalid policies, and worker wake-ups now passed. This indicated that the resource reservation change corrected several problems. Through this attempt, I learned that dispatching a job and starting its execution are separate events. Resources must be reserved as soon as a job is dispatched so that the scheduler does not allocate more capacity than is available.

Attempt 2 – Fixing the Manager Shutdown Condition

After completing the resource reservation fix, I worked on the three remaining failing tests. I suspected that the manager was stopping too early when there were temporarily no waiting jobs, even though the producer had not finished submitting all the jobs. I examined the should_stop() function and changed its condition so the manager would only stop when the waiting queue was empty and the producer had finished submitting jobs. This prevents the manager from shutting down during gaps between job arrivals. I ran cargo test again after making the change. All 17 active tests passed, with only one ignored test. This included the three tests that had previously failed. I learned that an empty queue does not necessarily mean the program is finished. The manager must also know whether the producer has completed its work.

Attempt 3 – Improving the Scheduling Policy

After fixing the manager shutdown condition, I moved on to improving the scheduling policy. The original implementation used FIFO scheduling and only checked the first job in the queue. This could cause head-of-line blocking when the first job did not fit the available capacity, even if other jobs could run. I changed the pop() function to search through the waiting queue and select the first job that fits the available capacity. This allows smaller jobs to be dispatched instead of making every job wait behind one that cannot currently run.

After making the change, I ran all 17 active tests passed, with one ignored test. I then asked AI to review my progress and explain what I should do next. AI recommended adding a specific test to prove that the scheduler could skip a job that did not fit and dispatch a smaller one. This would help verify that the new behavior actually worked instead of relying only on the existing tests. I decided to follow this recommendation and add a targeted test in src/tests.rs before considering this change fully verified. I added a new test called fit_aware_dispatch_skips_blocking_head_job to src/tests.rs. Initially, I accidentally placed the test inside another function, so Rust did not recognize it as a separate test. After moving it outside the existing function, it ran successfully. The test confirmed that the scheduler skips a job that does not fit and selects a smaller job instead. After running cargo test again, all 18 active tests passed. This gave me direct evidence that the scheduling change worked as intended.

I asked AI to review my progress again, and it recommended investigating worker synchronization because the original implementation held the receiver's Mutex lock while processing jobs. I searched the source code and found the issue in run_worker() in src/solution.rs. I changed the implementation so the receiver lock is released immediately after a worker receives a job, rather than remaining locked during execution. This allows other workers to receive jobs while another worker is busy. The changes resulted in all 18 active tests passing, with one ignored test. The execution time also decreased from approximately 1.52 seconds to 0.55 seconds. This suggested that the synchronization change improved how workers handled incoming jobs, although I still needed a dedicated test to verify that multiple workers were executing jobs concurrently.
To verify the worker synchronization change, I added another test called workers_execute_tasks_concurrently to src/tests.r. The test creates eight jobs that arrive at the same time and checks whether at least two jobs have overlapping execution periods. The test passed, confirming that multiple workers can execute jobs concurrently. The project now has 19 passing tests, no failures, and one ignored benchmark test. This gave me additional confidence that the worker synchronization change was working correctly.

Step 3: 







Step 4: 