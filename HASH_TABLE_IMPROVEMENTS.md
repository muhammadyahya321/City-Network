# Hash Table Dynamic Resizing Guide

## Problem with Fixed Capacities

### Current Issues:
1. **Memory Waste**: If capacity is too large (e.g., 1000 for citizens), memory is wasted
2. **Performance Degradation**: If capacity is too small, load factor increases → more collisions → O(n) performance
3. **No Scalability**: Cannot adapt to actual data size
4. **Fixed Limits**: Cannot grow beyond initial capacity

### Example Problems:
- `CitizenHashTable(1000)` - Wastes memory if only 100 citizens
- `PharmacyHashTable(100)` - Degrades performance if 200 pharmacies added
- `DoctorHashTable(100)` - May hit capacity limit in large hospitals

## Solution: Dynamic Resizing (Rehashing)

### Key Concepts:

1. **Load Factor**: `size / capacity`
   - Optimal: 0.75 (75% full)
   - When load factor ≥ 0.75, resize is needed

2. **Resize Strategy**: Double the capacity
   - Old capacity: 100 → New capacity: 200
   - Rehash all existing entries with new capacity

3. **Rehashing**: Recalculate hash for all entries
   - Hash function uses `% capacity`, so changing capacity changes indices
   - Must move all nodes to new bucket locations

## Implementation Steps

### Step 1: Add Load Factor Constant
```cpp
static const double LOAD_FACTOR_THRESHOLD = 0.75;
```

### Step 2: Modify Hash Function
```cpp
// OLD: Uses member variable
int hashFunction(const string& key) const {
    return hash % capacity;
}

// NEW: Takes capacity as parameter
int hashFunction(const string& key, int tableCapacity) const {
    return hash % tableCapacity;
}
```

### Step 3: Add Resize Method
```cpp
void resize() {
    int oldCapacity = capacity;
    HashNode** oldTable = table;
    
    // Double capacity
    capacity = capacity * 2;
    table = new HashNode * [capacity];
    for (int i = 0; i < capacity; i++) {
        table[i] = nullptr;
    }
    
    // Rehash all entries
    size = 0;
    for (int i = 0; i < oldCapacity; i++) {
        HashNode* current = oldTable[i];
        while (current != nullptr) {
            HashNode* next = current->next;
            int newIndex = hashFunction(current->key, capacity);
            current->next = table[newIndex];
            table[newIndex] = current;
            current = next;
            size++;
        }
    }
    
    delete[] oldTable;
}
```

### Step 4: Add Load Factor Check
```cpp
bool needsResize() const {
    if (capacity == 0) return true;
    double loadFactor = static_cast<double>(size) / capacity;
    return loadFactor >= LOAD_FACTOR_THRESHOLD;
}
```

### Step 5: Update Insert Method
```cpp
void insert(const string& key, const Pharmacy& value) {
    // Check BEFORE inserting
    if (needsResize()) {
        resize();
    }
    
    // ... rest of insert logic
}
```

## Benefits

### 1. **Automatic Scaling**
- Starts small (e.g., 16), grows as needed
- No memory waste for small datasets
- No performance issues for large datasets

### 2. **Maintains O(1) Performance**
- Load factor stays below threshold
- Minimal collisions
- Fast lookups

### 3. **Memory Efficient**
- Only allocates what's needed
- Grows proportionally to data size

### 4. **No Manual Tuning**
- System automatically adjusts
- Works for any data size

## Performance Analysis

### Time Complexity:
- **Insert**: O(1) amortized (occasional O(n) resize)
- **Search**: O(1) average
- **Delete**: O(1) average

### Space Complexity:
- **Worst Case**: O(n) where n = number of entries
- **Average Case**: O(n) with low overhead

## Migration Guide

### For Each Hash Table:

1. **Add constants**:
   ```cpp
   static const double LOAD_FACTOR_THRESHOLD = 0.75;
   ```

2. **Modify hashFunction**:
   ```cpp
   int hashFunction(const string& key, int tableCapacity) const
   ```

3. **Add resize() method** (copy from example)

4. **Add needsResize() method**

5. **Update insert()** to check and resize

6. **Update constructor** to use smaller default (e.g., 16 instead of 100)

7. **Update all hashFunction calls** to pass capacity parameter

## Example: Before vs After

### Before (Fixed Capacity):
```cpp
PharmacyHashTable pharmacies(100); // Fixed at 100
// Problem: If 150 pharmacies added, performance degrades
```

### After (Dynamic):
```cpp
DynamicPharmacyHashTable pharmacies(16); // Starts at 16
// Automatically resizes to 32, 64, 128, 256 as needed
// Always maintains optimal load factor
```

## Testing

### Test Cases:
1. **Small Dataset**: 10 entries → Should stay at initial capacity
2. **Medium Dataset**: 50 entries → Should resize once or twice
3. **Large Dataset**: 500 entries → Should resize multiple times
4. **Load Factor Check**: Verify load factor stays < 0.75

### Expected Behavior:
- Initial capacity: 16
- After 12 inserts (75%): Resize to 32
- After 24 inserts (75%): Resize to 64
- And so on...

## Notes

1. **Resize is Expensive**: O(n) operation, but amortized O(1)
2. **Choose Good Threshold**: 0.75 is standard, but can be adjusted
3. **Minimum Capacity**: Start with at least 16 to avoid frequent resizing
4. **Prime Numbers**: Some implementations use prime capacities for better distribution






