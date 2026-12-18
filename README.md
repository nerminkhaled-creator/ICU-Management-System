# ICU Management System

A console-based ICU patient management system written in **C++** using Object-Oriented Programming (OOP) principles. It tracks patients, bed assignments, and vital signs, and automatically flags patients whose vitals are abnormal.

## Features

- Add new patients with diagnosis, bed number, and vital signs
- View all patients with their current vitals and status
- Update a patient's vitals
- Automatic alerts: each patient is classified as `NORMAL`, `WARNING`, or `CRITICAL`
- Bed management (beds 101-106, or 0 for no bed) with duplicate ID and occupied-bed checks
- Input validation for all numeric entries
- Data is saved to `icu_simple.txt` on exit and loaded on the next start

## OOP Concepts Used

| Concept | Where |
|---|---|
| Inheritance | `Patient` inherits from `Person` |
| Polymorphism | Virtual `getRole()` and `printInfo()` overridden in `Patient` |
| Encapsulation | Private/protected members with getters and setters |
| Composition | `Patient` contains a `Vitals` object; `ICUManager` holds a `vector<Patient>` |
| File I/O | Save and load patient records with `fstream` |

## Vitals Classification

| Status | Condition (any of) |
|---|---|
| CRITICAL | O2 < 90, HR > 130 or < 50, Temp >= 39.0 or < 35.0, BP >= 180 or < 80 |
| WARNING | O2 < 95, HR > 100 or < 60, Temp > 37.5 or < 36.0, BP > 120 or < 90 |
| NORMAL | Everything else |

## How to Run

```bash
g++ ICU.cpp -o icu
./icu          # on Windows: icu.exe
```

Menu:

```
1. Show Patients | 2. Add Patient | 3. Update Vitals | 4. Alerts | 0. Exit
```

On the first run, two demo patients are loaded automatically.

## Repository Contents

| File | Description |
|---|---|
| `ICU.cpp` | Source code |
| `ICU_OOP_Project.pptx` | Project presentation |
| `ICU_Application.apk` | Android application |
| `VIDEO_DEMO_ICU.mp4` | Demo video |

