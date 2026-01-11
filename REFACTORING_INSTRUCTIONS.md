# Code Refactoring Instructions

## Overview
The codebase needs to be split from a single `FileName.cpp` into modular header files. This document provides step-by-step instructions.

## Step-by-Step Process

### Step 1: Create Base Headers (Already Done)
- ✅ utilities.h / utilities.cpp
- ✅ data_structures.h / data_structures.cpp

### Step 2: Create Data Structure Headers
Create these files by extracting the corresponding sections from `FileName.cpp`:

1. **priority_queue.h / priority_queue.cpp**
   - Extract: `PriorityQueueInt` class (lines ~290-418)
   - Extract: `PriorityQueueString` class (lines ~420-548)
   - Include: `#include "utilities.h"`

2. **stack_queue.h / stack_queue.cpp**
   - Extract: `RouteHistoryStack` class (lines ~552-600)
   - Extract: `Passenger` struct (lines ~604-611)
   - Extract: `PassengerQueue` class (lines ~615-661)
   - Include: `#include "data_structures.h"`

3. **graph.h / graph.cpp**
   - Update existing `TransportRouteNetwork.h` to include proper dependencies
   - Extract: `MainGraph` class (lines ~671-810)
   - Include: `#include "data_structures.h"`, `#include "priority_queue.h"`, `#include "TransportRouteNetwork.h"`

4. **tree.h / tree.cpp**
   - Extract: `TreeNode` struct (lines ~815-860)
   - Extract: `FamilyTreeNode` struct (lines ~4364-4418)
   - Include: `#include "data_structures.h"`

### Step 3: Create Data Models Header
5. **data_models.h**
   - Extract all struct definitions:
     - `Bus` (lines ~864-1131)
     - `BusStop` (lines ~1133-1137)
     - `School` (lines ~1139-1150)
     - `Hospital` (lines ~1152-1159)
     - `Pharmacy` (lines ~1161-1165)
     - `Medicine` (lines ~1167-1172)
     - `Citizen` (lines ~1174-1183)
     - `Mall` (lines ~1185-1190)
     - `Product` (lines ~1192-1197)
     - `Facility` (lines ~1199-1204)
     - `Doctor` (lines ~1206-1211)
     - `Patient` (lines ~1213-1219)
     - `Faculty` (lines ~1221-1226)
     - `Student` (lines ~1228-1233)
     - `TransportHub` (lines ~2714-2721)
   - Include: `#include "data_structures.h"`, `#include "tree.h"`

### Step 4: Create Hash Tables Header
6. **hash_tables.h / hash_tables.cpp**
   - Extract all hash table classes (lines ~1238-2713):
     - `BusHashTable`
     - `BusStopHashTable`
     - `SchoolHashTable`
     - `HospitalHashTable`
     - `PharmacyHashTable`
     - `MedicineHashTable`
     - `MallHashTable`
     - `ProductHashTable`
     - `CitizenHashTable`
     - `FacilityHashTable`
     - `DoctorHashTable`
     - `PatientHashTable`
     - `FacultyHashTable`
     - `StudentHashTable`
     - `HubHashTable`
   - Include: `#include "data_models.h"`

### Step 5: Create System Class Headers
7. **transport_system.h / transport_system.cpp**
   - Extract: `TransportSystem` class (lines ~2808-3690)
   - Include: All necessary headers

8. **education_system.h / education_system.cpp**
   - Extract: `EducationSystem` class (lines ~3675-4099)
   - Extract: `OrganogramVisualizer` class (lines ~3521-3674)
   - Include: All necessary headers

9. **medical_system.h / medical_system.cpp**
   - Extract: `MedicalSystem` class (lines ~3930-4369)
   - Include: All necessary headers

10. **commercial_system.h / commercial_system.cpp**
    - Extract: `CommercialSystem` class (lines ~4200-4297)
    - Include: All necessary headers

11. **population_system.h / population_system.cpp**
    - Extract: `PopulationSystem` class (lines ~4563-4951)
    - Extract: `FamilyTree` class (lines ~4420-4560)
    - Extract: `IslamabadHierarchy` class (lines ~4298-4362)
    - Include: All necessary headers

12. **facilities_system.h / facilities_system.cpp**
    - Update existing `PublicFacilitiesSystem.h` to include proper dependencies
    - Include: All necessary headers

13. **smart_city_system.h / smart_city_system.cpp**
    - Extract: `SmartCitySystem` class (lines ~4955-6089)
    - Include: All system headers

### Step 6: Create Main File
14. **main.cpp**
    - Extract: `main()` function (lines ~6091-6096)
    - Include: `#include "smart_city_system.h"`

## Important Notes

1. **Forward Declarations**: Use forward declarations when possible to reduce compile time
2. **Include Guards**: All headers should use `#pragma once`
3. **Dependencies**: Follow the dependency order specified in `HEADER_FILES_GUIDE.md`
4. **Implementation Files**: Each `.h` file should have a corresponding `.cpp` file with implementations
5. **Update Existing Files**: 
   - `TransportRouteNetwork.h` needs to include `data_structures.h` and `priority_queue.h`
   - `PublicFacilitiesSystem.h` needs to include `hash_tables.h` and `data_models.h`

## Testing
After refactoring:
1. Compile all `.cpp` files together
2. Test each module independently
3. Ensure all functionality works as before

## Compilation Command
```bash
g++ -o smart_city *.cpp -lsfml-graphics -lsfml-window -lsfml-system
```

