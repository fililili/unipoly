# unipoly
The lib will support unfied polymorphism in c. Which is both dynamic and static.

Before implemation, let me explain what to do.

In Swift, we can do dynamic polymorphism like that:
```Swift
protocol Speak {
    func speak()
}

struct Dog: Speak {
    func speak() {
        print("Woof!")
    }
}

struct Cat: Speak {
    func speak() {
        print("Meow!")
    }
}

let animals : [any Speak] = [Dog(), Cat()]
for animal in animals {
    animal.speak()
}

```
It's easy to understand. However, Swift can also to dynamic polymorphism like that:
```Swift
func speakGeneric<T: Speak>(_ animal: T) {
    animal.speak()
}

for animal in animals {
    speakGeneric(animal)
}
```
So, what's the difference between these two way of dynamic polymorphism?
The OOP like way (`animal.speak()`) is totally wrong. We should use generic function way (`speakGeneric(animal)`).
We can prove that in another example:
```Swift
let comps : [any Comparable] = [1, 2.0, "hello"]

func selfCompare<T: Comparable>(_ a: T) -> Bool {
    return a < a
}

for c in comps {
    print(selfCompare(c))
}
```
If we want do self compare, the OOP way cannot work because it cannot prove we compare two same type object, but the generic function way can. The compiler can get extra type information from generic function way.
What's more, we can even use it do sort dynamicly:
```Swift
protocol SortableCollection: MutableCollection, RandomAccessCollection where Element: Comparable {
}

extension Array: SortableCollection where Element: Comparable {}

func sortCollection<C: SortableCollection>(_ collection: C) {
    let sored_collection = collection.sorted()
    print(sored_collection)
}

var intergers: [Int] = [5, 2, 9, 1]
sortCollection(intergers)

var floats: [Double] = [3.0, 2.0, 1.0, 100.0]
sortCollection(floats)

var collections: [any SortableCollection] = [intergers, floats]
for index in collections.indices {
    let collection = collections[index]
    sortCollection(collection)
}
```
That's just existential type, `exists a, F a <=> forall b, (forall a, F a -> b) -> b`, if we have an existential type `exists a, F a`, we just have a type `forall b, (forall a, F a -> b) -> b`. That means, if we have an existential type `exists a, F a` and a generic function `forall a, F a -> b`, we can get value b direclty.

In fact, we can simply do same thing in c lauguage like that:
```c
#include <stddef.h>
#include <stdbool.h>
#include <stdio.h>
#include <string.h>

// ==================== Implementation for int array ====================

typedef struct {
    int* data;
    size_t size;
} IntArray;

// Get size of int array
size_t int_array_get_size(const IntArray* arr) {
    return arr->size;
}

// Get pointer to int array element
int* int_array_get_elem(IntArray* arr, size_t index) {
    if (index < arr->size) {
        return &arr->data[index];
    }
    return NULL;
}

// Swap two int elements
void int_swap(int* a, int* b) {
    int temp = *a;
    *a = *b;
    *b = temp;
}

// Compare two int elements (ascending)
bool int_compare_asc(const int* a, const int* b) {
    return *a > *b;
}

// Print int element
void int_print_element(const int* elem) {
    printf("%d", *elem);
}

// ==================== Implementation for double array ====================

typedef struct {
    double data[8]; // Fixed size array of 8
} DoubleArray;

// Get size of double array - always returns 8
size_t double_array_get_size(const DoubleArray* arr) {
    return 8;
}

// Get pointer to double array element
double* double_array_get_elem(DoubleArray* arr, size_t index) {
    if (index < 8) { // Always check index < 8
        return &arr->data[index];
    }
    return NULL;
}

// Swap two double elements
void double_swap(double* a, double* b) {
    double temp = *a;
    *a = *b;
    *b = temp;
}

// Compare two double elements (ascending)
bool double_compare_asc(const double* a, const double* b) {
    return *a > *b;
}

// Print double element
void double_print_element(const double* elem) {
    printf("%.2f", *elem);
}

// ==================== Sortable struct definition ====================

// Define generic Container and Element types
typedef struct Container Container;
typedef struct Element Element;
// Sortable struct macro definition - now includes print function pointer
#define DEFINE_SORTABLE(Container, Element) \
typedef struct { \
    Container* container; \
    size_t (*get_size)(const Container*); \
    Element* (*get_elem)(Container*, size_t); \
    void (*swap)(Element*, Element*); \
    bool (*compare)(const Element*, const Element*); \
    void (*print_element)(const Element*); \
} Sortable##Container##Element
DEFINE_SORTABLE(Container, Element);

// Sorting algorithm implementation
static void bubble_sort(SortableContainerElement* sortable) {
    size_t size = sortable->get_size(sortable->container);
    for (size_t i = 0; i < size; i++) {
        for (size_t j = 0; j < size - i - 1; j++) {
            Element* elem1 = sortable->get_elem(sortable->container, j);
            Element* elem2 = sortable->get_elem(sortable->container, j + 1);
            if (sortable->compare(elem1, elem2)) {
                sortable->swap(elem1, elem2);
            }
        }
    }
}

// Generic function to print array - uses print_element from Sortable struct
void print_array(SortableContainerElement* sortable) {
    size_t size = sortable->get_size(sortable->container);
    printf("Array (Size: %zu): [", size);
    
    for (size_t i = 0; i < size; i++) {
        void* elem = sortable->get_elem(sortable->container, i);
        sortable->print_element(elem);
        
        if (i < size - 1) {
            printf(", ");
        }
    }
    printf("]\n");
}

// Additional formatted print function
void print_array_formatted(SortableContainerElement* sortable, const char* label) {
    printf("=== %s ===\n", label);
    print_array(sortable);
    printf("\n");
}

// Print all arrays in batch
void print_all_arrays(SortableContainerElement* sortables[], size_t count) {
    printf("=== All Arrays Status ===\n");
    for (size_t i = 0; i < count; i++) {
        printf("Array %zu: ", i + 1);
        print_array(sortables[i]);
    }
    printf("===================\n\n");
}

// Use macro to define two Sortable structs
DEFINE_SORTABLE(IntArray, int);
DEFINE_SORTABLE(DoubleArray, double);

int main() {
    // Create mixed-type Sortable pointer array
    SortableContainerElement* sortables[2];
    
    // Manually create int array
    int int_data[] = {5, 2, 8, 1, 9, 3};
    IntArray int_array = {int_data, 6};
    
    // Create and configure int Sortable struct (using pointer)
    SortableIntArrayint int_sortable;
    int_sortable.container = &int_array;
    int_sortable.get_size = int_array_get_size;
    int_sortable.get_elem = int_array_get_elem;
    int_sortable.swap = int_swap;
    int_sortable.compare = int_compare_asc;
    int_sortable.print_element = int_print_element;
    
    sortables[0] = (SortableContainerElement*)(&int_sortable);
    
    // Manually create double array
    DoubleArray double_array = {{3.14, 1.41, 2.71, 0.99, 4.56, 7.89, 6.28, 5.43}};
    
    // Create and configure double Sortable struct (using pointer)
    SortableDoubleArraydouble double_sortable;
    double_sortable.container = &double_array;
    double_sortable.get_size = double_array_get_size;
    double_sortable.get_elem = double_array_get_elem;
    double_sortable.swap = double_swap;
    double_sortable.compare = double_compare_asc;
    double_sortable.print_element = double_print_element;
    
    sortables[1] = (SortableContainerElement*)(&double_sortable);
    
    printf("=== Dynamic Polymorphism Demo: Mixed-Type Array Sorting ===\n\n");
    
    // Initial state
    printf("=== Before Sorting ===");
    print_all_arrays(sortables, 2);
    
    // Sort each array
    for (int i = 0; i < 2; i++) {
        bubble_sort(sortables[i]);
    }
    
    // Final state
    printf("=== After Sorting ===");
    print_all_arrays(sortables, 2);
    
    return 0;
}
```
Incomplete type is always a pointer, we use it as a holder for any type and use it do type check.
However, of course c is not so type safe. To fix that, I will try to implement an new c attribute [[any_type]]. [[any_type]] is used for incomplete type declaration. Once an incomplete type is declared as incomplete type:
1. follow the source of obj with [[any_type]], we should not mix [[any_type]] obj from difference source what's more, if we want to create an [[any_type]] obj, we should create it from single source.
2. if a function use [[any_type]], it should be [[always_inline]], then it's faster as template.

After that, we should provide some c libs by that.
