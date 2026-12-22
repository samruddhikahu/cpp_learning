# C++ Study Plan

Four-week sequence for learning and practicing the topics in the course outline. Tick a topic when you have studied it and can explain or apply it. Use the benchmarks below to decide when to tick an exercise. Record session details and review dates in [`progress.md`](progress.md); use [`README.md`](README.md) as the current dashboard.

## Suggested public resources

Use the resources that fit the topic and your available time. The optional resources are enrichment, not prerequisites.

- [CppCon](https://cppcon.org/) — conference talks; search for talks on the current week's topics.
- *C++ Crash Course*, 2nd edition — book resource listed in the original plan.
- [Effective Modern C++](https://www.oreilly.com/library/view/effective-modern-c/9781491908419/) by Scott Meyers — book resource listed in the original plan.
- *C++ Move Semantics — The Complete Guide* by Nicolai Josuttis — optional; see the [author's book page](https://www.cppmove.com/).
- Udacity memory management course — optional resource listed in the original plan; check Udacity for current availability.

## Exercise completion benchmarks

Use these benchmarks for each week's exercise checklist:

1. **Quiz:** Score at least 80% (8 out of 10 on a 10-question quiz). Record the score and missed questions in [`progress.md`](progress.md).
2. **Explain:** Correctly explain 2–3 concepts from the week's topic in your own words.
3. **Debug:** Successfully debug at least two problems or code examples; aim for three. Note what caused each issue and how you fixed it.
4. **Short coding:** Complete one or two 15–20 minute examples. Save the source code in that week's folder in this repository: `Week1/`, `Week2/`, `Week3/`, or `Week4/`.
5. **45-minute coding:** Complete one 45-minute example on your office laptop.
6. **End-of-week coding:** Complete one coding example or project on either your office laptop or your personal laptop.

## Week 1 — RAII, scope, and lifetime

**Goal:** Understand object lifetime and use resource-owning objects so cleanup happens reliably.

### Topics

- [ ] Automatic vs. dynamic storage
- [ ] Construction and destruction order
- [ ] RAII (Resource Acquisition Is Initialization)
- [ ] Raw pointers and references as non-owning handles
- [ ] Rule of Zero

### Resources

- [ ] Find and watch a relevant CppCon lecture.
- [ ] Read the relevant *C++ Crash Course* (2nd edition) section.
- [ ] Optional: Udacity memory management course.
- [ ] Optional: *C++ Move Semantics — The Complete Guide*.
- [ ] Consult *Effective Modern C++* where relevant.

### Exercises

- [ ] Score at least 80% on the quiz and log the results.
- [ ] Correctly explain 2–3 concepts in your own words.
- [ ] Successfully debug at least two lifetime or cleanup problems; aim for three.
- [ ] Complete one or two 15–20 minute coding examples and save them in `Week1/`.
- [ ] Complete one 45-minute coding example on your office laptop.
- [ ] Complete an end-of-week example or project on either laptop that uses RAII and makes ownership clear.

**Notes / project idea:** _Add your notes or project link here._

## Week 2 — Copy and move semantics

**Goal:** Understand how values are copied and moved, and how to design types that manage resources safely.

### Topics

- [ ] Lvalues and rvalues
- [ ] Copy vs. move construction
- [ ] Move assignment
- [ ] Rule of Five vs. Rule of Zero
- [ ] Valid but unspecified moved-from states
- [ ] `std::move` as a cast
- [ ] Why `noexcept` matters to containers

### Resources

- [ ] Find and watch a relevant CppCon lecture.
- [ ] Read the relevant *C++ Crash Course* (2nd edition) section.
- [ ] Optional: Udacity memory management course.
- [ ] Optional: *C++ Move Semantics — The Complete Guide*.
- [ ] Consult *Effective Modern C++* where relevant.

### Exercises

- [ ] Score at least 80% on the quiz and log the results.
- [ ] Correctly explain 2–3 concepts in your own words.
- [ ] Successfully debug at least two copy or move problems; aim for three.
- [ ] Complete one or two 15–20 minute coding examples and save them in `Week2/`.
- [ ] Complete one 45-minute coding example on your office laptop.
- [ ] Complete an end-of-week example or project on either laptop that demonstrates copy and move behavior.

**Notes / project idea:** _Add your notes or project link here._

## Week 3 — Smart pointers and cycles

**Goal:** Choose smart pointers according to ownership and understand how shared ownership can form cycles.

### Topics

- [ ] `std::unique_ptr` and ownership transfer
- [ ] `std::make_unique`
- [ ] `std::shared_ptr` control blocks
- [ ] Strong and weak reference counts
- [ ] Aliasing constructors (conceptually)
- [ ] `std::make_shared`
- [ ] `std::enable_shared_from_this`
- [ ] Cyclic ownership and how to break a cycle
- [ ] Smart pointers as function parameters

### Resources

- [ ] Find and watch a relevant CppCon lecture.
- [ ] Read the relevant *C++ Crash Course* (2nd edition) section.
- [ ] Optional: Udacity memory management course.
- [ ] Optional: *C++ Move Semantics — The Complete Guide*.
- [ ] Consult *Effective Modern C++* where relevant.

### Exercises

- [ ] Score at least 80% on the quiz and log the results.
- [ ] Correctly explain 2–3 concepts in your own words.
- [ ] Successfully debug at least two ownership, lifetime, or reference-cycle problems; aim for three.
- [ ] Complete one or two 15–20 minute coding examples and save them in `Week3/`.
- [ ] Complete one 45-minute coding example on your office laptop.
- [ ] Complete an end-of-week example or project on either laptop that demonstrates appropriate smart-pointer ownership.

**Notes / project idea:** _Add your notes or project link here._

## Week 4 — Callbacks, exception safety, and review

**Goal:** Manage object lifetimes in callbacks and apply exception-safety guarantees to updates and cleanup.

### Topics

- [ ] Lambda capture by value and by reference
- [ ] Capturing `this`
- [ ] Capture `*this` by value (C++17)
- [ ] Lifetime concerns with asynchronous callbacks
- [ ] Basic, strong, and no-throw exception guarantees
- [ ] Destructors and exception safety
- [ ] Transactional update patterns

### Resources

- [ ] Find and watch a relevant CppCon lecture.
- [ ] Read the relevant *C++ Crash Course* (2nd edition) section.
- [ ] Optional: Udacity memory management course.
- [ ] Optional: *C++ Move Semantics — The Complete Guide*.
- [ ] Consult *Effective Modern C++* where relevant.

### Exercises

- [ ] Score at least 80% on the quiz and log the results.
- [ ] Correctly explain 2–3 concepts in your own words.
- [ ] Successfully debug at least two callback-lifetime or exception-safety problems; aim for three.
- [ ] Complete one or two 15–20 minute coding examples and save them in `Week4/`. Use one to compare `[this]` (captures a pointer to the original object) with `[*this]` (captures a copy of the object).
- [ ] Complete one 45-minute coding example on your office laptop.
- [ ] Complete an end-of-week example or project on either laptop that uses callbacks and a safe update pattern.
- [ ] Review the topics from Weeks 1–4 and note any that need more practice.

**Notes / project idea:** _Add your notes or project link here._

