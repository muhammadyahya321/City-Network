# Header Files Organization Guide

This document describes the modular header file structure for the Smart City Management System.

## Header File Structure

### Base Layer (No Dependencies)
1. **utilities.h / utilities.cpp**
   - All utility functions (string manipulation, number conversion, CSV parsing)
   - No dependencies

2. **data_structures.h / data_structures.cpp**
   - Coordinate struct
   - StringNode struct
   - Depends on: utilities.h

### Data Structure Layer
3. **priority_queue.h / priority_queue.cpp**
   - PriorityQueueInt class
   - PriorityQueueString class
   - Depends on: utilities.h

4. **stack_queue.h / stack_queue.cpp**
   - RouteHistoryStack class
   - PassengerQueue class
   - Passenger struct
   - Depends on: data_structures.h

5. **graph.h / graph.cpp**
   - TransportRouteNetwork class (already exists, needs update)
   - MainGraph class
   - Depends on: data_structures.h, priority_queue.h

6. **tree.h / tree.cpp**
   - TreeNode struct
   - FamilyTreeNode struct
   - Depends on: data_structures.h

### Data Models Layer
7. **data_models.h**
   - All struct definitions (Bus, Hospital, School, etc.)
   - Depends on: data_structures.h, tree.h

### Hash Tables Layer
8. **hash_tables.h / hash_tables.cpp**
   - All hash table classes
   - Depends on: data_models.h

### System Classes Layer
9. **transport_system.h / transport_system.cpp**
   - TransportSystem class
   - Depends on: hash_tables.h, graph.h, stack_queue.h

10. **education_system.h / education_system.cpp**
    - EducationSystem class
    - Depends on: hash_tables.h, graph.h, tree.h

11. **medical_system.h / medical_system.cpp**
    - MedicalSystem class
    - Depends on: hash_tables.h, graph.h

12. **commercial_system.h / commercial_system.cpp**
    - CommercialSystem class
    - Depends on: hash_tables.h, graph.h

13. **population_system.h / population_system.cpp**
    - PopulationSystem class
    - Depends on: hash_tables.h, graph.h, tree.h

14. **facilities_system.h / facilities_system.cpp**
    - PublicFacilitiesSystem class (already exists, needs update)
    - Depends on: hash_tables.h, graph.h

15. **smart_city_system.h / smart_city_system.cpp**
    - SmartCitySystem class
    - Depends on: All system headers

### Main Entry Point
16. **main.cpp**
    - Main function
    - Depends on: smart_city_system.h

## Include Order
When including headers, follow this order:
1. Standard library headers
2. Base layer (utilities, data_structures)
3. Data structure layer (priority_queue, stack_queue, graph, tree)
4. Data models
5. Hash tables
6. System classes
7. Main system

## Compilation
All .cpp files should be compiled together:
```
g++ -o smart_city *.cpp -lsfml-graphics -lsfml-window -lsfml-system
```

