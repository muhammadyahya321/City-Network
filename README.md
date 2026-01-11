# 🏙️ Smart City Management System - Islamabad

A comprehensive data structures project implementing a Smart City Management System for Islamabad using various data structures including Graphs, Hash Tables, Trees, Queues, Stacks, and Priority Queues.

## 📋 Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Data Structures Implemented](#data-structures-implemented)
- [System Architecture](#system-architecture)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Technologies Used](#technologies-used)
- [Key Algorithms](#key-algorithms)
- [Dataset](#dataset)
- [Documentation](#documentation)
- [Contributing](#contributing)
- [License](#license)

## 🎯 Overview

This project implements a Smart City Management System that manages various city services including transportation, education, healthcare, commercial activities, population, and public facilities. The system uses advanced data structures to provide efficient operations like shortest path finding, nearest facility location, and hierarchical data management.

**Key Highlights:**
- ✅ 6 Major System Modules
- ✅ 15+ Custom Data Structure Implementations
- ✅ Graph-based Navigation System
- ✅ Real-time Route Simulation
- ✅ Emergency Response System
- ✅ Interactive Visual Organograms (SFML)

## ✨ Features

### 🚌 Transport System
- **Bus Management**: Register buses, manage routes, track school buses
- **Route Planning**: Dijkstra's algorithm for shortest path calculation
- **Bus Stop Network**: Graph-based bus stop connections
- **School Bus Tracking**: Dedicated school bus management with student assignment
- **Passenger Queue**: Circular queue for passenger management
- **Route History**: Stack-based route history logging
- **Airport/Rail Integration**: Connect transport hubs to bus network
- **Real-time Simulation**: Animated journey simulation

### 🏥 Medical System
- **Hospital Registry**: Register hospitals with emergency bed capacity
- **Emergency Rankings**: Priority queue for hospitals with most beds
- **Pharmacy Management**: Register pharmacies and medicines
- **Medicine Search**: Hash table-based medicine lookup by name/formula
- **Nearest Hospital**: Graph-based nearest hospital finding
- **Doctor & Patient Management**: Complete medical personnel tracking
- **Emergency Routing**: Automatic ambulance dispatch system

### 🎓 Education System
- **School Management**: Register schools with ratings and subjects
- **School Organograms**: 3-level tree hierarchy (School → Department → Class)
- **Visual Organograms**: Interactive SFML-based tree visualization
- **Subject-based Search**: Find schools offering specific subjects
- **Top Rankings**: Priority queue-based school rankings
- **Faculty & Student Management**: Complete education personnel tracking
- **Nearest School Finder**: Location-based school search

### 🏬 Commercial System
- **Mall Management**: Register shopping malls with locations
- **Product Catalog**: Hash table-based product management
- **Category Search**: Search products by category
- **Nearest Mall**: Graph-based nearest mall finding
- **CSV Export**: Save mall data to CSV files

### 👥 Population & Housing
- **Citizen Registry**: CNIC-based citizen registration
- **Islamabad Hierarchy**: N-ary tree for administrative structure (Zone → Sector → Street)
- **Family Trees**: 3-level family tree structure (House → Family → Individual)
- **Housing Network**: Graph-based housing location management
- **Statistical Analysis**: Population demographics and analysis

### 🏛️ Public Facilities
- **Facility Management**: Register public facilities
- **Location Services**: Graph-based facility lookup
- **Integration**: Connected to city-wide graph network

## 📊 Data Structures Implemented

### Core Data Structures

#### 1. **Graph (Adjacency List)**
- **Implementation**: `TransportRouteNetwork` class
- **Location**: `TransportNetwork.h`
- **Features**:
  - Weighted edges for distance calculation
  - Multiple graph instances (transport, medical, commercial, education, facilities, housing)
  - Vertex addition with coordinates
  - Bidirectional edge support
  - **Usage**: Shortest path finding, nearest neighbor search

#### 2. **Hash Tables (Separate Chaining)**
- **Implementation**: 15+ hash table classes
- **Location**: `HashTables.h`
- **Hash Function**: Polynomial rolling hash (`hash * 31 + key[i]`) with modular hashing
- **Collision Resolution**: Separate chaining with linked lists
- **Hash Tables**:
  - `BusHashTable`, `BusStopHashTable`
  - `SchoolHashTable`, `HospitalHashTable`, `PharmacyHashTable`
  - `MedicineHashTable`, `MallHashTable`, `ProductHashTable`
  - `CitizenHashTable`, `FacilityHashTable`
  - `DoctorHashTable`, `PatientHashTable`
  - `FacultyHashTable`, `StudentHashTable`, `HubHashTable`
- **Operations**: O(1) average lookup, insert, delete

#### 3. **Priority Queue (Min-Heap)**
- **Implementation**: `PriorityQueueInt` and `PriorityQueueString`
- **Location**: `PriorityQueue.h`
- **Features**:
  - Array-based binary heap
  - Manual heapify operations
  - Used in Dijkstra's algorithm
  - Max-heap simulation via negative priorities
- **Usage**: Hospital rankings, school rankings, Dijkstra's algorithm

#### 4. **N-ary Trees**
- **Implementation**: `TreeNode` struct
- **Location**: `NAryTree.h`
- **Applications**:
  - **School Organograms**: 3-level hierarchy (School → Department → Class)
  - **Islamabad Hierarchy**: Zone → Sector → Street structure
  - **Family Trees**: House → Family → Individual structure
- **Features**: Dynamic child capacity, recursive traversal, visualization support

#### 5. **Singly Linked List**
- **Implementation**: `StringNode` struct
- **Location**: `HelperFunction.h`
- **Usage**: Bus route management, student assignments
- **Operations**: Insert, delete, traverse, display

#### 6. **Circular Queue**
- **Implementation**: `PassengerQueue` class
- **Location**: `Passanger.h`
- **Features**: Array-based with front/rear pointers, modulo arithmetic
- **Usage**: Passenger queue management in transport system

#### 7. **Stack (Linked List)**
- **Implementation**: `RouteHistoryStack` class
- **Location**: `RouteHistory.h`
- **Features**: LIFO operations, linked list implementation
- **Usage**: Route history logging

## 🏗️ System Architecture

```
SmartCitySystem (MainSystem.h)
├── TransportSystem (TransportSystem.h)
│   ├── BusHashTable
│   ├── BusStopHashTable
│   ├── HubHashTable
│   ├── TransportRouteNetwork (Graph)
│   ├── PassengerQueue (Circular Queue)
│   └── RouteHistoryStack (Stack)
│
├── EducationSystem (EducationSystem.h)
│   ├── SchoolHashTable
│   ├── FacultyHashTable
│   ├── StudentHashTable
│   ├── TransportRouteNetwork (Graph)
│   ├── PriorityQueueString (School Rankings)
│   └── TreeNode (School Organograms)
│
├── MedicalSystem (MedicalSystem.h)
│   ├── HospitalHashTable
│   ├── PharmacyHashTable
│   ├── MedicineHashTable
│   ├── DoctorHashTable
│   ├── PatientHashTable
│   ├── TransportRouteNetwork (Graph)
│   └── PriorityQueueString (Emergency Rankings)
│
├── CommercialSystem (CommercialSystem.h)
│   ├── MallHashTable
│   ├── ProductHashTable
│   └── TransportRouteNetwork (Graph)
│
├── PopulationSystem (PopulationSystem.h)
│   ├── CitizenHashTable
│   ├── TransportRouteNetwork (Graph)
│   ├── IslamabadHierarchy (N-ary Tree)
│   └── FamilyTree (N-ary Tree)
│
├── PublicFacilitiesSystem (PublicFacilities.h)
│   ├── FacilityHashTable
│   └── TransportRouteNetwork (Graph)
│
└── MainGraph (MainGraph.h)
    └── Aggregates all module graphs for unified queries
```

## 🚀 Installation

### Prerequisites

- **C++ Compiler**: GCC or MSVC (C++11 or later)
- **SFML Library** (for visual organograms): Version 2.x
- **CMake** (optional, for easier building)

### Windows Installation

1. **Clone the repository**:
   ```bash
   git clone <repository-url>
   cd "ABC Project"
   ```

2. **Install SFML** (if not already installed):
   - Download SFML from [https://www.sfml-dev.org/download.php](https://www.sfml-dev.org/download.php)
   - Extract to a folder and note the path

3. **Open Visual Studio**:
   - Open `ABC Project.sln` in Visual Studio
   - Configure SFML paths if needed
   - Build the project (F7 or Build → Build Solution)

### Linux/Mac Installation

1. **Install dependencies**:
   ```bash
   # Ubuntu/Debian
   sudo apt-get install build-essential libsfml-dev

   # macOS
   brew install sfml
   ```

2. **Compile the project**:
   ```bash
   g++ -o smart_city *.cpp -lsfml-graphics -lsfml-window -lsfml-system
   ```

3. **Run**:
   ```bash
   ./smart_city
   ```

## 💻 Usage

### Running the Application

1. **Launch the program**:
   ```bash
   # Windows
   "ABC Project.exe"

   # Linux/Mac
   ./smart_city
   ```

2. **Main Menu Options**:
   ```
   ========================================
      SMART CITY MANAGEMENT SYSTEM
   ========================================
   1.  Transport Sector
   2.  Education Sector
   3.  Medical Sector
   4.  Commercial Sector
   5.  Population & Housing
   6.  Public Facilities
   7.  Load Sample Data
   8.  [Bonus] Emergency Transport Routing
   9.  Exit
   ```

### Loading Sample Data

Option 7 loads pre-configured data from CSV files in the `SmartCity_dataset/` folder:
- `buses.csv` - Bus information
- `stops.csv` - Bus stop locations
- `schools.csv` - School data with subjects
- `hospitals.csv` - Hospital information
- `pharmacies.csv` - Pharmacy and medicine data
- `population.csv` - Citizen records
- `hubs.csv` - Airport and rail stations
- `malls.csv` - Shopping mall data

### Example Operations

#### Transport System
```
1. Register Bus → Enter bus number, company, current stop
2. Add Bus Stop → Register new bus stop with coordinates
3. Find Shortest Path → Get optimal route between two stops
4. Find Nearest Bus → Location-based bus finding
5. School Bus Operations → Track and manage school buses
```

#### Medical System
```
1. Register Hospital → Add hospital with bed capacity
2. Find Nearest Hospital → Get closest medical facility
3. Search Medicine → Lookup medicine by name/formula
4. Emergency Rankings → View hospitals by bed availability
5. Emergency Routing → Automatic ambulance dispatch
```

#### Education System
```
1. Register School → Add school with rating and location
2. Build Organogram → Create 3-level school hierarchy
3. Visual Organogram → Interactive SFML visualization
4. Search by Subject → Find schools offering specific subjects
5. Top Rankings → View highest rated schools
```

## 📁 Project Structure

```
ABC Project/
│
├── Core System Files
│   ├── MainSystem.h              # Main SmartCitySystem class
│   ├── TransportSystem.h         # Transport module
│   ├── EducationSystem.h         # Education module
│   ├── MedicalSystem.h           # Medical module
│   ├── CommercialSystem.h        # Commercial module
│   ├── PopulationSystem.h        # Population module
│   └── PublicFacilities.h        # Facilities module
│
├── Data Structures
│   ├── TransportNetwork.h        # Graph (Adjacency List)
│   ├── HashTables.h              # All hash table classes
│   ├── PriorityQueue.h           # Min-heap implementation
│   ├── NAryTree.h                # Tree node structure
│   ├── RouteHistory.h            # Stack implementation
│   └── Passanger.h               # Circular queue
│
├── Supporting Files
│   ├── DataModels.h              # All struct definitions
│   ├── HelperFunction.h          # Utility functions
│   ├── MainGraph.h               # Graph aggregation
│   └── FamilySystem.h            # Family tree implementation
│
├── Dataset
│   └── SmartCity_dataset/
│       ├── buses.csv
│       ├── stops.csv
│       ├── schools.csv
│       ├── hospitals.csv
│       ├── pharmacies.csv
│       ├── population.csv
│       ├── hubs.csv
│       └── malls.csv
│
├── Documentation
│   ├── README.md                 # This file
│   ├── HEADER_FILES_GUIDE.md     # File organization guide
│   ├── REFACTORING_INSTRUCTIONS.md
│   └── HASH_TABLE_IMPROVEMENTS.md
│
└── Build Files
    ├── ABC Project.vcxproj       # Visual Studio project
    ├── ABC Project.sln           # Visual Studio solution
    └── abc.cpp                   # Test file
```

## 🔧 Technologies Used

- **Programming Language**: C++ (C++11 standard)
- **Graphics Library**: SFML 2.x (for visual organograms)
- **Data Structures**: Custom implementations (no STL containers)
- **File Format**: CSV for data storage
- **Development Environment**: Visual Studio / GCC

## 🧮 Key Algorithms

### 1. **Dijkstra's Shortest Path Algorithm**
- **Location**: `TransportNetwork.h::dijkstra()`
- **Complexity**: O(V log V + E) with priority queue
- **Usage**: Finding shortest routes between locations
- **Implementation**: Custom priority queue, distance arrays, path reconstruction

### 2. **Polynomial Rolling Hash**
- **Formula**: `hash = hash * 31 + key[i]`
- **Usage**: Hash table key hashing
- **Complexity**: O(n) where n = key length

### 3. **Binary Heap Operations**
- **heapifyUp()**: O(log n)
- **heapifyDown()**: O(log n)
- **extractMin()**: O(log n)
- **insert()**: O(log n)

### 4. **Linear Search for Nearest Neighbor**
- **Complexity**: O(n)
- **Usage**: Finding nearest hospital/school/mall
- **Distance**: Euclidean distance calculation

### 5. **Tree Traversal (Recursive)**
- **Complexity**: O(n) where n = number of nodes
- **Usage**: Displaying organograms, family trees, hierarchies

## 📈 Dataset Format

### CSV Files Structure

**buses.csv**:
```csv
BusNo,Company,CurrentStop
BUS001,Metro Bus,Stop001
```

**stops.csv**:
```csv
StopID,Name,Latitude,Longitude
Stop001,Main Stop,33.6844,73.0479
```

**schools.csv**:
```csv
SchoolID,Name,Sector,Rating,Subjects
SCH001,ABC School,F-8,4.5,"Mathematics,Science,English"
```

**hospitals.csv**:
```csv
HospitalID,Name,Sector,EmergencyBeds,Specialization,Latitude,Longitude
H01,City Hospital,G-10,50,Emergency,33.6844,73.0479
```

## 📚 Documentation

Additional documentation files:
- `HEADER_FILES_GUIDE.md` - File organization and dependency structure
- `REFACTORING_INSTRUCTIONS.md` - Code refactoring guidelines
- `HASH_TABLE_IMPROVEMENTS.md` - Hash table enhancement suggestions

## 🎯 Key Features by Module

### Transport Module
- ✅ Bus and bus stop management
- ✅ Graph-based route network
- ✅ Dijkstra's shortest path algorithm
- ✅ School bus tracking and assignment
- ✅ Passenger queue (circular queue)
- ✅ Route history (stack)
- ✅ Airport/rail integration
- ✅ Real-time route simulation

### Education Module
- ✅ School registration with ratings
- ✅ 3-level organogram tree (School → Department → Class)
- ✅ Interactive SFML visual organogram
- ✅ Subject-based school search
- ✅ Priority queue-based rankings
- ✅ Faculty and student management

### Medical Module
- ✅ Hospital registration with emergency beds
- ✅ Priority queue for emergency rankings
- ✅ Pharmacy and medicine management
- ✅ Double-key medicine hashing (name + formula)
- ✅ Doctor and patient tracking
- ✅ Emergency routing system

### Commercial Module
- ✅ Mall registration with locations
- ✅ Product catalog management
- ✅ Category-based product search
- ✅ Graph-based nearest mall finding

### Population Module
- ✅ Citizen registration (CNIC-based)
- ✅ Islamabad hierarchy tree (Zone → Sector → Street)
- ✅ Family tree structure (House → Family → Individual)
- ✅ Statistical analysis capabilities

## 🐛 Troubleshooting

### Common Issues

1. **SFML Not Found**:
   - Ensure SFML libraries are in the correct path
   - Check linker settings in Visual Studio
   - Verify SFML DLL files are in the executable directory

2. **CSV Loading Errors**:
   - Ensure CSV files are in `SmartCity_dataset/` folder
   - Check file paths and format
   - Verify CSV file encoding (should be UTF-8)

3. **Compilation Errors**:
   - Ensure C++11 or later standard is enabled
   - Check all header files are present
   - Verify include paths are correct

## 🤝 Contributing

Contributions are welcome! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

### Code Style Guidelines

- Use meaningful variable and function names
- Add comments for complex logic
- Follow existing code structure
- Ensure all tests pass

## 📝 License

This project is part of an academic assignment. Please refer to your institution's academic integrity policy before using this code.

## 👨‍💻 Author

Developed as part of a Data Structures course project.

## 🙏 Acknowledgments

- SFML Community for the graphics library
- C++ Standard Library for base functionality
- Academic advisors and course instructors

---

## 📊 Project Statistics

- **Total Lines of Code**: 10,000+
- **Data Structures**: 7 types
- **Hash Tables**: 15+ implementations
- **System Modules**: 6 major modules
- **Algorithms**: 5+ key algorithms
- **CSV Datasets**: 8 files

## 🎓 Learning Outcomes

This project demonstrates:
- ✅ Implementation of fundamental data structures
- ✅ Graph algorithms (Dijkstra's)
- ✅ Hash table collision resolution
- ✅ Tree data structures and traversal
- ✅ Priority queue and heap operations
- ✅ Queue and stack applications
- ✅ Object-oriented design principles
- ✅ System architecture and modularity
- ✅ File I/O and data persistence
- ✅ GUI integration (SFML)

---

**Note**: This is an educational project demonstrating data structure implementations. All data structures are manually implemented without using STL containers (except for basic I/O operations).
