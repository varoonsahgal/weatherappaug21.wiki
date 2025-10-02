Got it ✅ — here’s a **full reference solution** to the Futures & Promises Capstone Lab, with **detailed instructor notes and talking points**. This will let you run the exercise as both a coding lab *and* a teaching session.

---

# Capstone Lab Solution: Parallel Web Crawler with Futures & Promises

---

## 📌 Instructor Overview

This solution ties together:

* **std::async** for launching tasks.
* **std::future** for result passing.
* **Exception propagation** through futures.
* **Timeouts** (`wait_for`).
* **Task chaining** (fetch → process).
* **Scaling** (multiple pages, random delays, random failures).

👉 Teaching angle: Students see how futures/promises map directly onto a real-world async system.

---

## 💻 Full Code

```cpp
#include <iostream>
#include <thread>
#include <future>
#include <vector>
#include <string>
#include <chrono>
#include <stdexcept>
#include <cstdlib>
#include <ctime>
#include <algorithm>

// -----------------------------
// Simulated Page Fetch
// -----------------------------
std::vector<std::string> fetchPage(const std::string& url, int delay, bool fail = false) {
    std::cout << "[Fetch] Starting " << url << "...\n";
    std::this_thread::sleep_for(std::chrono::milliseconds(delay));

    if (fail) {
        throw std::runtime_error("Failed to fetch: " + url);
    }

    std::cout << "[Fetch] Finished " << url << "\n";

    // Simulated links
    return {url + "/link1", url + "/link2", url + "/link3"};
}

// -----------------------------
// Simulated Link Processing
// -----------------------------
std::vector<std::string> processLinks(const std::vector<std::string>& links) {
    std::vector<std::string> processed;
    for (auto& link : links) {
        std::string upper = link;
        std::transform(upper.begin(), upper.end(), upper.begin(), ::toupper);
        processed.push_back(upper);
    }
    return processed;
}

// -----------------------------
// Main Program
// -----------------------------
int main() {
    srand((unsigned) time(nullptr));

    // Part E: Scale up to multiple pages
    std::vector<std::string> urls;
    for (int i = 1; i <= 10; i++) {
        urls.push_back("page" + std::to_string(i));
    }

    std::vector<std::future<std::vector<std::string>>> futures;

    // Launch fetches asynchronously
    for (int i = 0; i < urls.size(); i++) {
        int delay = 200 + rand() % 1000;   // random delay 200–1200ms
        bool fail = (rand() % 100 < 20);   // ~20% chance to fail

        futures.push_back(std::async(std::launch::async, fetchPage, urls[i], delay, fail));
    }

    std::vector<std::string> allLinks;

    // Collect results with timeout + error handling
    for (int i = 0; i < futures.size(); i++) {
        auto& f = futures[i];
        std::future_status status = f.wait_for(std::chrono::milliseconds(800)); // timeout = 800ms

        if (status == std::future_status::ready) {
            try {
                auto links = f.get();

                // Process links asynchronously (chaining)
                auto processedFuture = std::async(std::launch::async, processLinks, links);
                auto processedLinks = processedFuture.get();

                allLinks.insert(allLinks.end(), processedLinks.begin(), processedLinks.end());
            } catch (const std::exception& e) {
                std::cout << "[Error] " << e.what() << "\n";
            }
        } else if (status == std::future_status::timeout) {
            std::cout << "[Timeout] " << urls[i] << " took too long\n";
        }
    }

    // Final report
    std::cout << "\n=== Final Collected Links ===\n";
    for (auto& link : allLinks) {
        std::cout << " - " << link << "\n";
    }

    return 0;
}
```

---

## 🎓 Instructor Notes & Talking Points

### Step 1: Async Tasks with Futures

* **Code section**: launching fetches with `std::async`.
* **Talking point**:

  > “Each fetch returns a `future` that represents a result we don’t yet have.
  > Think of it as a receipt you’ll redeem later when the result is ready.”

### Step 2: Exception Handling

* **Code section**: inside the loop, wrapping `f.get()` in `try/catch`.
* **Talking point**:

  > “Unlike raw threads, exceptions in async tasks are not lost.
  > Futures propagate exceptions back to the main thread cleanly.”

### Step 3: Timeouts with `wait_for`

* **Code section**: `f.wait_for(std::chrono::milliseconds(800))`.
* **Talking point**:

  > “If a fetch takes too long, we don’t want to block forever.
  > Futures let us poll or timeout so the program stays responsive.”

### Step 4: Chaining Work

* **Code section**: launching `processLinks` via another `std::async`.
* **Talking point**:

  > “Here we chain tasks: fetch a page, then process links.
  > This mimics a real async pipeline: one future produces input for the next stage.”

### Step 5: Scaling & Random Failures

* **Code section**: loop generating 10 URLs with random delay/failure.
* **Talking point**:

  > “This simulates reality: network calls are unpredictable.
  > Async programming shines when some tasks succeed, others fail, but your system as a whole still makes progress.”

---

## 📝 Suggested Student Reflection Questions

1. How does exception propagation via futures make code more reliable compared to raw threads?
2. What happens if you replace `std::launch::async` with `std::launch::deferred`?
3. How would you extend this system to allow multiple consumers of the same result? (Hint: `std::shared_future`).
4. Why is timeout handling critical in real-world systems?

---

## 🔧 Extensions for Advanced Students

* **Shared Futures**: Let multiple threads process the same fetched results.
* **Thread Pool**: Replace `std::async` with a custom thread pool returning futures.
* **Statistics**: Count total pages fetched, failed, timed out.

---


---

