# Linux Kernel Mailbox — Hospital ER Simulation

I built a kernel-backed message mailbox system in C for CMSC 421 (Operating Systems) at UMBC, then used it to support a multithreaded emergency-room simulation. The project helped me explore how user-space programs communicate with the kernel, how shared resources are managed, and how scheduling policies affect fairness.

**Environment:** C · Linux 5.15 · POSIX threads · Debian · QEMU · Git

## 1. What I built

The project has two parts: custom kernel system calls for managing mailboxes and messages, and a user-space simulation that uses mailboxes as priority queues. Admission desk threads produce simulated patients, doctor threads consume them, and an aging policy (re-triage) increases the priority of patients who have waited for a long time. The simulation is an operating systems exercise, not a clinical decision-making system.

## 2. Architecture and design

```mermaid
flowchart TB
    subgraph U["User space"]
        A["Admission desk threads (producers)"]
        H["Hospital coordination: mutex and condition variables"]
        D["Doctor threads (consumers)"]
        A --> H
        H --> D
    end
    subgraph K["Kernel space"]
        S["Custom mailbox system calls"]
        M["Priority-ordered mailboxes"]
        Q["FIFO message queues"]
        S <--> M
        M <--> Q
    end
    H <-->|"Mailbox operations through system calls"| S
```

*Conceptual architecture: user-space threads coordinate access to a bounded waiting room while custom system calls provide access to kernel-resident mailbox data.*

- **Kernel data structures:** Messages are organized within mailboxes, with FIFO ordering inside a mailbox and priority ordering across nonempty mailboxes. The kernel must manage the lifetime of these data structures and their dynamically allocated memory.
- **User/kernel boundary:** System calls provide a controlled interface to mailbox operations. User-provided memory addresses must be handled carefully when transferring data.
- **Producer-consumer synchronization:** A mutex protects shared waiting-room state, while condition variables let admission desks wait when the room is full and doctors wait when no patients are available (until all work is finished).
- **Scheduling:** Re-triage applies an aging policy to improve fairness for lower-priority simulated patients.

## 3. My biggest challenge: understanding kernel data structures

Of everything I worked on in this project, the hardest part for me to wrap my head around was the relationship between the mailboxes, the individual messages, and the pointers connecting them. It is a concept I am still working to understand more deeply. I had to think about more than just getting a message from one place to another: I needed to understand where the data lived, how its order was maintained, and what happened to memory when a message or mailbox was removed.

The important distinction was between two levels of ordering. Within a mailbox, the oldest message comes out first. Across nonempty mailboxes, the mailbox with the lowest ID takes priority. Understanding that separation helped me connect the kernel's data structures to the priority queues used by the hospital simulation.

When I revisited the project, I ran the message-ordering tests. All 14 checks passed, including mixed mailbox creation order, FIFO retrieval and preservation of message contents. I also ran 12 invalid-pointer checks; all passed, including tests that confirmed a failed retrieval did not destroy an existing message. Seeing the tests pass helped me connect the abstract ideas of pointers, memory safety and ordering to actual behavior.

The other major challenges were coordinating the producer and consumer threads, understanding the system-call boundary, and addressing starvation. The re-triage experiment made the scheduling trade-off especially clear: promoting lower-priority patients reduces their waiting time, but increases competition in other queues.

## 4. Demonstration and validation

I ran the simulation in my modified Linux kernel in a Debian VM. A small ten-patient run completed with every patient treated exactly once. I also ran two 300-patient simulations using the same admission desks, doctors and waiting-room capacity, with re-triage disabled and enabled respectively.

### Average waiting time by original priority

| ESI group | Without re-triage | With re-triage |
| --- | ---: | ---: |
| 1 | 0.8 | 1.0 |
| 2 | 1.8 | 6.2 |
| 3 | 2.4 | 17.8 |
| 4 | 6.5 | 28.3 |
| 5 | 80.4 | 38.5 |

Waiting time is measured in subsequent patient admissions, not minutes. In these runs, ESI 5 average waiting time fell by approximately **52.1%**, and its longest wait fell from 109 to 43 admissions (**60.6% lower**). Both runs treated all 300 patients exactly once; the enabled run recorded 448 promotion events. The result illustrates a fairness trade-off rather than a general reduction in waiting time for every priority group. Thread scheduling may change the exact results between runs.

### Kernel validation

| Area | Result |
| --- | --- |
| Invalid user-space pointers and message integrity | 12 passed, 0 failed |
| Mailbox priority and FIFO message ordering | 14 passed, 0 failed |

**[Watch the 31-second kernel mailbox and hospital simulation demonstration](./kernel-mailbox-demo.mp4)**

| Time | What the recording verifies |
| --- | --- |
| 0:00–0:10 | Kernel memory safety and ordered mailbox retrieval: 26 checks passed across two test programs. |
| 0:10–0:21 | The user-space simulation uses the kernel mailbox system to coordinate concurrent patient processing. |
| 0:21–0:31 | Two comparable 300-patient runs demonstrate the effect of enabling starvation prevention. |

The table above reports the two runs shown in this recording.

## 5. What I would do differently

If I were to rebuild this project, my first priority would be getting more comfortable with the kernel data structures before implementing the system calls. I would draw out the mailbox and message relationships and trace how the pointers change during insertion, retrieval and deletion. That would help me reason about memory ownership and avoid losing track of allocated objects.

I would also expand the memory-safety and concurrency tests, checking that unsuccessful operations leave data intact and that simultaneous operations behave consistently. Finally, I would repeat the simulation with different workloads and re-triage thresholds to better understand the trade-off between urgency, fairness and waiting time.

Revisiting the project made me realize how connected these concepts are. The experience gives me a practical starting point for studying Linux kernel security and memory-safety issues in greater depth.

## 6. Technical skills

- C programming and kernel data structures
- Custom Linux system calls and user/kernel communication
- Dynamic memory management and user-space pointer validation
- POSIX threads, mutexes and condition variables
- Bounded-buffer producer-consumer synchronization
- Priority queues, FIFO ordering and starvation prevention
- Software testing and performance trade-off analysis
- Debian, QEMU and Git

---

Complete source code is maintained in a private academic repository. Private review may be arranged upon request, subject to course policy.
