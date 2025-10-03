
---

# ✅ Solution Handout: Dining Philosophers Problem

---

## 1. What You Saw in the Starter Code

* The philosophers each grab their **left chopstick first**, then the right.
* If all five philosophers do this simultaneously:

  * Each one holds a left chopstick.
  * Each waits for the right chopstick, which is already held by their neighbor.
* This forms a **circular wait** (each philosopher depends on the next).
* Because the other Coffman conditions also hold (mutual exclusion, hold-and-wait, no preemption), deadlock can occur.

👉 **Demonstration:** The program often “hangs” — output shows some philosophers stuck forever after picking up one chopstick.

---

## 2. Why Deadlock Happens

* **Mutual exclusion:** A chopstick can only be held by one philosopher.
* **Hold and wait:** Each philosopher holds their left chopstick while waiting for the right one.
* **No preemption:** A philosopher won’t give up their chopstick voluntarily.
* **Circular wait:** Philosopher 0 waits for Philosopher 1’s chopstick, Philosopher 1 waits for Philosopher 2, …, Philosopher 4 waits for Philosopher 0.

All 4 conditions = deadlock.

---

## 3. How to Fix the Deadlock

There are several valid strategies. Here are three common ones:

---

### **Solution A: Enforce a Global Lock Order**

Always acquire chopsticks in the same order (lowest ID first, then highest).

```cpp
void philosopher(int id) {
    int left = id;
    int right = (id + 1) % N;

    while (true) {
        std::cout << "Philosopher " << id << " is thinking.\n";
        std::this_thread::sleep_for(std::chrono::milliseconds(500));

        int first = std::min(left, right);
        int second = std::max(left, right);

        std::lock(chopsticks[first], chopsticks[second]);
        std::lock_guard<std::mutex> lock1(chopsticks[first], std::adopt_lock);
        std::lock_guard<std::mutex> lock2(chopsticks[second], std::adopt_lock);

        std::cout << "Philosopher " << id << " is eating!\n";
        std::this_thread::sleep_for(std::chrono::milliseconds(500));
    }
}
```

✅ Deadlock-free: no circular wait is possible because all locks follow a consistent global order.

---

### **Solution B: Make One Philosopher Behave Differently**

For example, philosopher 4 picks up the **right** chopstick first. This breaks the cycle.

```cpp
void philosopher(int id) {
    int left = id;
    int right = (id + 1) % N;

    while (true) {
        std::cout << "Philosopher " << id << " is thinking.\n";
        std::this_thread::sleep_for(std::chrono::milliseconds(500));

        if (id == N - 1) {
            chopsticks[right].lock();
            chopsticks[left].lock();
        } else {
            chopsticks[left].lock();
            chopsticks[right].lock();
        }

        std::cout << "Philosopher " << id << " is eating!\n";
        std::this_thread::sleep_for(std::chrono::milliseconds(500));

        chopsticks[left].unlock();
        chopsticks[right].unlock();
    }
}
```

✅ Deadlock-free: cycle broken because at least one philosopher’s lock order is reversed.

---

### **Solution C: Non-blocking Try-Lock (Avoid Waiting Forever)**

Philosophers give up if they can’t grab both chopsticks and try again later.

```cpp
void philosopher(int id) {
    int left = id;
    int right = (id + 1) % N;

    while (true) {
        std::cout << "Philosopher " << id << " is thinking.\n";
        std::this_thread::sleep_for(std::chrono::milliseconds(500));

        if (chopsticks[left].try_lock()) {
            if (chopsticks[right].try_lock()) {
                std::cout << "Philosopher " << id << " is eating!\n";
                std::this_thread::sleep_for(std::chrono::milliseconds(500));
                chopsticks[right].unlock();
                chopsticks[left].unlock();
            } else {
                chopsticks[left].unlock();
                std::this_thread::sleep_for(std::chrono::milliseconds(100));
            }
        }
    }
}
```

✅ Deadlock-free: no one waits forever — they back off and retry.
❌ But not perfectly fair — some philosophers may starve.

---

## 4. Challenge Extensions (Ideas)

* **Fairness:** Add a queue or semaphore to track who gets to eat next.
* **Visualization:** Print which chopsticks are held and when philosophers are waiting.
* **Improved Try-Lock:** Add random sleep durations to reduce collisions and starvation.

---

## 5. Key Takeaways

* Deadlock arises from the **four Coffman conditions**.
* To prevent it: break at least **one condition**.
* Common fixes in this problem:

  1. Consistent lock ordering.
  2. Change one philosopher’s strategy.
  3. Non-blocking attempts with retry logic.


---