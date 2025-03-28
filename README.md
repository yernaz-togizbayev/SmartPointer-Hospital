# 🏥 Smart Pointer Health Care System – Programming 2 Project

This project is a simulation of a healthcare system built using modern C++ principles and serves as an assignment for the **Programming 2** course. The key learning focus is on **smart pointers**, **class design**, and **safe resource management** in C++.

---

## 📚 Course Context

**Course**: Programming 2  
**Main Focus**:
- Proper use of `std::shared_ptr` and `std::weak_ptr`
- Class composition and inheritance
- Resource management and ownership
- Polymorphism and virtual methods
- STL containers (`std::map`, `std::set`)
- Operator overloading
- Runtime exception safety

---

## 🗂️ Project Structure

| File             | Description |
|------------------|-------------|
| `illness.h/cpp`  | Defines `Illness` and `Medical_Specialty` enum. |
| `patient.h/cpp`  | Models `Patient` objects, their diseases, and their ability to pay and be treated. |
| `hcp.h/cpp`      | Abstract `Health_Care_Provider` base class and its subclasses: `Teaching`, `Smart`, and `Semi_Smart`. |
| `hospital.h/cpp` | Implements `Hospital` and `Special_Hospital`, including management of patients and HCPs. |

---

## 🩺 Core Concepts Modeled

### 🧬 Illness & Specialties
- Each illness is associated with a `Medical_Specialty`.
- Custom comparison and output operators defined.

### 🧑‍⚕️ Health Care Providers (HCPs)
- Abstract base class `Health_Care_Provider`.
- Subclasses include:
  - `Teaching_Health_Care_Provider`: Can teach topics to others.
  - `Smart_Health_Care_Provider`: Gains wealth upon learning.
  - `Semi_Smart_HCP`: Learns selectively every 2nd time.

### 🧍 Patient
- Patients have:
  - A name and age
  - A set of illnesses
  - A wallet (`wealth`)
- Can be diagnosed, cured, or treated depending on specialty coverage.

### 🏥 Hospital
- Maintains:
  - `shared_ptr` to HCPs
  - `weak_ptr` to Patients
- Can admit, dismiss, and retrieve medical records.
- `Special_Hospital` only admits patients with illnesses that match its specialty set.

---

## 🚀 Example Behavior

```cpp
auto cardiologist = std::make_shared<Teaching_Health_Care_Provider>(
    50, "Dr. Heart", {Medical_Specialty::Cardiology}, 1000
);
auto patient = std::make_shared<Patient>(
    "John Doe", 45, { Illness{Medical_Specialty::Cardiology, "Arrhythmia"} }
);

Hospital general("General Hospital");
general.sign_hcp(cardiologist);
general.admit_patient(patient);

// Dr. Heart performs a procedure
cardiologist->perform_procedure(100, patient, Medical_Specialty::Cardiology);
```

---

## 🔧 Building the Project
Make sure you're using a compiler that supports C++17 or later. Example:
```bash
g++ -std=c++17 -Wall -Wextra *.cpp -o healthcare_sim
```

---

 ## 💡 Notes
- Smart pointers are used throughout to ensure proper memory safety and avoid leaks.
- weak_ptr is used for patients to simulate real-world patient discharge (expiration).
- Includes exception safety for invalid data (e.g., empty names, negative ages).
- Adheres to class responsibilities and clear object ownership.

