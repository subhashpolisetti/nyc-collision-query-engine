<div align="center">

# 🚗 NYC Collision Query Engine

**High-performance C++17 data analytics library for NYC traffic collision data — SIMD-vectorized, OpenMP-parallelized, interface-driven**

[![C++17](https://img.shields.io/badge/C%2B%2B-17-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)](https://isocpp.org/)
[![OpenMP](https://img.shields.io/badge/OpenMP-Parallel-FF6B35?style=for-the-badge&logo=openmp&logoColor=white)](https://www.openmp.org/)
[![SIMD](https://img.shields.io/badge/SIMD-AVX%2FSSE-8A2BE2?style=for-the-badge&logo=intel&logoColor=white)](https://en.wikipedia.org/wiki/SIMD)
[![CMake](https://img.shields.io/badge/CMake-Build-064F8C?style=for-the-badge&logo=cmake&logoColor=white)](https://cmake.org/)

*Structure-of-Arrays layout · 32-byte aligned SIMD allocators · OpenMP vectorized queries · Thread-scaling benchmark 1–32 threads*

</div>

---

## ⚡ Impact at a Glance

<table>
  <tr>
    <td align="center">🗂️<br/><strong>Structure-of-Arrays</strong><br/><sub>Cache-optimal SoA layout vs AoS</sub></td>
    <td align="center">⚡<br/><strong>SIMD Vectorization</strong><br/><sub><code>#pragma omp simd</code> + prefix-sum scatter</sub></td>
    <td align="center">🔀<br/><strong>OpenMP Parallelism</strong><br/><sub>Parallel aggregation with reduction</sub></td>
    <td align="center">📐<br/><strong>32-Byte Aligned Allocator</strong><br/><sub>AVX-ready memory layout for injury arrays</sub></td>
  </tr>
  <tr>
    <td align="center">🗃️<br/><strong>10 Query Types</strong><br/><sub>Borough, geo-bounds, date, vehicle, injury/fatality</sub></td>
    <td align="center">🧩<br/><strong>Interface-Driven Design</strong><br/><sub>IRecord / IDataSet — swappable backends</sub></td>
    <td align="center">🗺️<br/><strong>10×10 Spatial Grid</strong><br/><sub>NYC geographic index for geo-bounds queries</sub></td>
    <td align="center">📊<br/><strong>Thread Scaling Benchmark</strong><br/><sub>1–32 threads, vectorized vs standard</sub></td>
  </tr>
</table>

---

## 🏛️ Architecture

```mermaid
flowchart TD
    CSV["📄 NYC Collision CSV\n(Motor Vehicle Crashes)"]
    Parser["🔍 CSVParser\nQuote-aware tokenizer"]

    subgraph LIB["📦 nycollision Library"]
        direction TB
        IR["IRecord\n(interface)"]
        IDS["IDataSet\n(interface)"]
        DS["DataSet\nArray-of-Structures\nstandard layout"]
        VDS["⚡ VectorizedDataSet\nStructure-of-Arrays\nSIMD + OpenMP"]
    end

    QUERY["🔎 Queries\nborough · geo-bounds · date\nvehicle-type · injury/fatality range"]

    CSV --> Parser --> DS & VDS
    IR --> DS & VDS
    IDS --> DS & VDS
    DS & VDS --> QUERY
```

---

## 🔩 Core Components

| Component | File | What It Does |
|-----------|------|--------------|
| **IRecord** | `include/.../core/IRecord.h` | Abstract interface for a collision record — location, time, casualties, vehicle info |
| **IDataSet** | `include/.../data/IDataSet.h` | Abstract interface — 10 query types, swappable backend |
| **DataSet** | `src/DataSet.cpp` | Standard Array-of-Structures implementation, multi-index |
| **VectorizedDataSet** | `src/VectorizedDataSet.cpp` | Optimized SoA + SIMD + OpenMP + aligned allocators |
| **CSVParser** | `src/CSVParser.cpp` | Quote-aware CSV tokenizer for NYC collision format |
| **AlignedAllocator** | `include/.../core/AlignedAllocator.h` | 32-byte aligned STL allocator for SIMD-ready int arrays |

---

## ⚙️ How It Works

### 1. 🗂️ Structure-of-Arrays Layout (VectorizedDataSet)

Instead of one object per record (AoS), all fields are stored in **parallel arrays**:

```cpp
// 32-byte aligned for AVX/SIMD operations
IntAligned32Vec persons_injured;   // all injury counts in one contiguous array
IntAligned32Vec persons_killed;
IntAligned32Vec pedestrians_injured;
// ... one array per casualty field

std::vector<float> latitudes;     // all latitudes contiguous
std::vector<float> longitudes;    // all longitudes contiguous
```

This layout lets the CPU prefetch entire arrays into cache and apply SIMD operations across them.

### 2. ⚡ SIMD-Vectorized Injury Query (`queryByInjuryRange`)

Uses a **prefix-sum scatter pattern** — SIMD-friendly and branch-free:

```cpp
// Step 1: SIMD mask — vectorized comparison across all records
#pragma omp simd
for (size_t i = 0; i < n; ++i)
    mask[i] = (persons_injured[i] >= min && persons_injured[i] <= max) ? 1 : 0;

// Step 2: Exclusive prefix sum → determines output positions
// Step 3: SIMD scatter — write matching indices to result
#pragma omp simd
for (size_t i = 0; i < n; ++i)
    if (mask[i]) resultIndices[prefix[i]] = i;
```

### 3. 🔀 OpenMP Parallel Aggregation (`countByBorough`)

```cpp
size_t count = 0;
#pragma omp parallel for reduction(+:count)
for (size_t i = 0; i < boroughs.size(); ++i)
    if (boroughs[i] == borough) count++;
```

Reduction avoids false sharing — each thread accumulates locally, merged at barrier.

### 4. 🗺️ Spatial Grid Index (Geographic Queries)

A **10×10 grid** over NYC bounds (40.47–40.92°N, -74.26 to -73.70°W) pre-indexes records by cell — geo-bounds queries scan only relevant cells instead of the full dataset.

### 5. 🏷️ String Pool (Memory Efficiency)

Vehicle types and contributing factors use **index-based string pools** — each unique string stored once, records store integer indices. Reduces memory fragmentation and improves cache utilization.

---

## 🔎 Query Types

| Query | Method | Index Used |
|-------|--------|-----------|
| 🏙️ Borough | `queryByBorough()` | `unordered_map` borough index |
| 📮 ZIP Code | `queryByZipCode()` | `unordered_map` zip index |
| 📅 Date Range | `queryByDateRange()` | `std::map` ordered date index |
| 🚗 Vehicle Type | `queryByVehicleType()` | `unordered_map` vehicle type index |
| 🤕 Injury Range | `queryByInjuryRange()` | SIMD prefix-sum scan |
| ☠️ Fatality Range | `queryByFatalityRange()` | `std::map` fatality index |
| 🗺️ Geo Bounds | `queryByGeoBounds()` | 10×10 spatial grid + SIMD |
| 🚶 Pedestrian Fatalities | `queryByPedestrianFatalities()` | Ordered range map |
| 🚲 Cyclist Fatalities | `queryByCyclistFatalities()` | Ordered range map |
| 🏎️ Motorist Fatalities | `queryByMotoristFatalities()` | Ordered range map |

---

## 📊 Benchmark Design

`main.cpp` runs a **side-by-side benchmark** of `DataSet` (AoS) vs `VectorizedDataSet` (SoA):

```
=== SIMD Performance Test for queryByInjuryRange ===
  Original avg:    X.XX ms
  Vectorized avg:  Y.YY ms
  SIMD Improvement: Z.ZZ%

=== Thread Scaling (countByBorough) — 1 to 32 threads ===
  Threads | Original (ms) | Vectorized (ms) | Improvement (%)
  --------+---------------+-----------------+----------------
       1  |     X.XX      |      Y.YY       |     Z.ZZ
      ...
      32  |     X.XX      |      Y.YY       |     Z.ZZ
```

Each result is the **average of 10 iterations** for statistical stability.

---

## 🚀 Build and Run

### Prerequisites

```bash
CMake 3.14+  |  C++17 compiler  |  OpenMP
```

### Build

```bash
mkdir build && cd build
cmake ..
make
```

### Run benchmark

```bash
./collision_example Motor_Vehicle_Collisions_Crashes.csv
```

Download dataset: [NYC Open Data — Motor Vehicle Collisions](https://data.cityofnewyork.us/Public-Safety/Motor-Vehicle-Collisions-Crashes/h9gi-nx95)

---

## 🛠️ Tech Stack

| Layer | Technology |
|-------|-----------|
| ![C++](https://img.shields.io/badge/Language-C%2B%2B17-00599C?style=flat-square&logo=cplusplus) | C++17 — templates, RAII, smart pointers |
| ![OpenMP](https://img.shields.io/badge/Parallelism-OpenMP-FF6B35?style=flat-square) | `#pragma omp parallel for`, `reduction`, `simd`, `collapse` |
| ![SIMD](https://img.shields.io/badge/Vectorization-SIMD%20%2F%20AVX-8A2BE2?style=flat-square) | `AlignedAllocator<int,32>` + `#pragma omp simd` |
| ![CMake](https://img.shields.io/badge/Build-CMake-064F8C?style=flat-square&logo=cmake) | CMake 3.14+ with install targets |

---

## 📐 Design Decisions & Trade-offs

| Decision | Why | Known Limitation |
|----------|-----|-----------------|
| SoA layout for injury/location arrays | Enables SIMD — contiguous same-type data in cache lines | Record reconstruction requires gathering from multiple arrays |
| `AlignedAllocator<int, 32>` | 32-byte alignment for AVX2 SIMD width | Slight memory overhead for small datasets |
| Prefix-sum scatter for injury query | Branch-free, SIMD-friendly result collection | Two passes over data vs one |
| `omp critical` in parallel load | Prevents race on shared index maps | Serializes index updates — limits load parallelism |
| String pool for vehicle types | Deduplication reduces memory footprint | O(n) linear scan in `addToStringPool` |

---

<div align="center">

**Built with C++17 · OpenMP · SIMD · CMake**

*High-Performance Computing · Cache Optimization · Data Analytics · Systems Programming*

</div>
