# Codebase Protection

## Understanding Memory Safety

Memory safety bugs are among the most common classes of software vulnerabilities. Attackers rely on memory corruption to subvert program behavior, elevate privileges, or bypass authentication (e.g., overwriting flags or function pointers) [[00:11:57](https://youtu.be/UZeSyodAszc?t=717)].
[[00:14:51](http://www.youtube.com/watch?v=UZeSyodAszc&t=891)].

- Intended vs. Unintended Behavior: Security relies on ensuring the program only performs intended operations; any "unintended" path is a potential exploit vector [[12:05](http://www.youtube.com/watch?v=UZeSyodAszc&t=725)].

- Chain of Exploits: Attackers often use one small bug as the first step in a chain to elevate privileges or attack the system kernel [[16:52](http://www.youtube.com/watch?v=UZeSyodAszc&t=1012)].

To prevent this, we must ensure:
* **Type Safety:** Prevent accidental access to memory through an unintended type [[00:16:14](https://youtu.be/UZeSyodAszc?t=974)].
* **Guaranteed Initialization:** Variables and memory must be initialized before they are used [[00:16:14](https://youtu.be/UZeSyodAszc?t=974)].
* **Thread Safety:** Prevent threads from stomping on each other’s memory space [[00:16:14](https://youtu.be/UZeSyodAszc?t=974)].

---

## Reducing Attack Surfaces

Even complicated codebases will have vulnerabilities. We protect our app by applying layered security [[00:18:06](https://youtu.be/UZeSyodAszc?t=1086)]:

1.  **Feature Minimalization:** Minimize the code that can be reached by external inputs. By restricting functionality to the minimum set required, you reduce the space an attacker has to work in [[00:21:13](https://youtu.be/UZeSyodAszc?t=1273)].
2.  **WebView Restrictions:** If using WebViews, utilize views that respect system-level security mitigations (like standardizing on modern WebKit frameworks) [[00:22:47](https://youtu.be/UZeSyodAszc?t=1367)].
3.  **Modernizing Code:** Incrementally migrate unsafe legacy codebases (C/C++) to Swift using **Strict Memory Safety Mode** and modern low-overhead span types [[00:08:51](https://youtu.be/UZeSyodAszc?t=531)].
4. **Memory Integrity Enforcement (MIE):** A system-level protection that causes a crash when a "use-after-free" or invalid memory access occurs, preventing the bug from being exploited for malicious purposes [[05:48:31](http://www.youtube.com/watch?v=UZeSyodAszc&t=20911)].

---

## Language-Level Protections (Swift vs. C/C++)

Migrating to Swift to gain built-in safety guarantees that C and C++ lacks [[00:8:51](http://www.youtube.com/watch?v=UZeSyodAszc&t=531)]:

1.  **Guaranteed Initialization:** Ensures memory is initialized before use [[00:16:14](http://www.youtube.com/watch?v=UZeSyodAszc&t=974)].
2.  **Type Safety:** Prevents accidental access to memory through incorrect types [[00:16:14](http://www.youtube.com/watch?v=UZeSyodAszc&t=974)].
3.  **Strict Memory Safety Mode:** Use this mode when migrating unsafe codebases to Swift to catch vulnerabilities during the transition[[00:09:09](http://www.youtube.com/watch?v=UZeSyodAszc&t=549)].
4. **Span Types::** For performance-critical code, use the new low-overhead Span types which provide performance similar to pointers but with safety checks [[00:08:51](http://www.youtube.com/watch?v=UZeSyodAszc&t=531)].

---

## Proactive Bug Hunting with Xcode Sanitizers

 Address Sanitizer (ASan) and Thread Sanitizer (TSan) are mutually exclusive. You cannot run both at the same time [[05:47:34](https://youtu.be/UZeSyodAszc?t=20854)]. To solve this, create two separate test plan configurations in CI/CD [[05:47:43](https://youtu.be/UZeSyodAszc?t=20863)].

To maintain a secure codebase, the team should integrate sanitizers into their automated testing plans.

### 1. Address Sanitizer (ASan)
* **Purpose:** Finds buffer overflows and "use-after-free" bugs [[05:48:01](https://youtu.be/UZeSyodAszc?t=20881)].
* **Best Used For:** CC, C++, and Objective-C codebases [[05:48:39](https://youtu.be/UZeSyodAszc?t=20919)].

### 2. Thread Sanitizer (TSan)
* **Purpose:** Detects data races where multiple threads access the same memory [[05:46:18](https://youtu.be/UZeSyodAszc?t=20778)].
* **Best Used For:** C or pre-concurrency Swift code [[05:47:00](https://youtu.be/UZeSyodAszc?t=20820)].

---

## Best Practices for the Team

To safeguarding our codebase we need to follow below steps :

* **Enable ASan:** Add Address Sanitizer to Xcode test plans for all C/C++/Obj-C code [[05:48:48](http://www.youtube.com/watch?v=UZeSyodAszc&t=20928)].

* **Enable TSan:** Add Thread Sanitizer to test plans to hunt down "unreproducible" data race bugs [[05:48:58](http://www.youtube.com/watch?v=UZeSyodAszc&t=20938)].

* **Adopt Swift Concurrency:** Transition to Swift's built-in concurrency model to prevent data races at compile-time [[05:49:07](http://www.youtube.com/watch?v=UZeSyodAszc&t=20947)].

* **Review Attack Surface:** Audit features to see if functionality can be disabled or restricted when not in use [[21:13](http://www.youtube.com/watch?v=UZeSyodAszc&t=1273)].

* **Investigate Explanatory Crashes:** If a crash is unexplained, use the sanitizers to check if it was caused by a memory safety violation [[05:49:16](http://www.youtube.com/watch?v=UZeSyodAszc&t=20956)].

---
