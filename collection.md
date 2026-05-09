# Collection
A collection is simply an object that represent a group of objects know as ets elements.

## collection framework
it is a set of interfaces and classes that help to manage group of object

### kay interfaces in collection framework
1. list=an ordered  collection that can contain duplicate elements(ex=ArryList,LinkedList)
2. Set=A collection that cannot cantain duplicate elements(ex=Hashset , TreeSet).
3. map=an interface that represent a collection of key value pair{ex=Hashmap,treemap}

# ArrayList

Arrylist in java is mainly for storing and managing a dynamic list of data.
 
Arrylist is a class from java collection framework that work like an array but more flexible.

# there are following methods of ArrayList following

## 1. Adding elements
```
ArrayList<String> list = new ArrayList<>();
list.add("Apple");
list.add("Banana");
```
## 2.Adds element at specific position
```
list.add(1, "Mango");
```
## 3.Gets element from index
```
System.out.println(list.get(0)); // Apple
```
## 4.Updates element
```
list.set(1, "Orange");
```
## 5.Removes element
```

list.remove(0);          // remove by index
list.remove("Banana");   // remove by value
```
## 6.size()
```

Returns number of elements

System.out.println(list.size());
```

## 7.Checks if element exists
```
list.contains("Apple"); // true or false
```
## 8.Removes all elements
```
list.clear();
```
## 9.Checks if list is empty
```
list.indexOf("Apple");
```

## 10.Returns index of element
```
list.indexOf("Apple");
```

## 11.Loop through ArrayList
```
for(String x : list){
    System.out.println(x);
}
```





```
import java.util.ArrayList;

public class Arrayliat {
    public static void main(String[] args) {
        ArrayList<Integer>list=new ArrayList<>();
                           list.add(20);
                           list.add(10);
                           list.add(50);

                           list.set(2,40 );

                        //    list.add(index 2, Element: 60);

                           for(int x: list){
                            System.out.println(x);
                           }
                        //    System.out.println(list.get(1)) ;
//  System.out.println(list.size());
// for(int i=0;i<list.size();i++){
//     System.out.println(list.get(i));

// }
//  list.remove(2);
// for(int x:list){
//     System.out.println(x);
// }

// System.out.println(list.contains(50));//cheack present or not
//  System.out.println(list.contains(80));     
    }   
}
```
# Comparator in ArrayList
A Comparator in Java is used to sort elements of an ArrayList in a custom way
### it is used 
You want descending order
You want to sort objects (Student, Employee, etc.)
You need multiple sorting conditions

### 1: Sort Integer ArrayList
```
import java.util.*;

public class Main {
    public static void main(String[] args) {
        ArrayList<Integer> list = new ArrayList<>();
        list.add(50);
        list.add(10);
        list.add(30);

        // Ascending
        Collections.sort(list);
        System.out.println(list);

        // Descending using Comparator
        Collections.sort(list, Comparator.reverseOrder());
        System.out.println(list);
    }
}
```
### Sort Custom Object
```
class Student {
    int age;
    String name;

    Student(int age, String name) {
        this.age = age;
        this.name = name;
    }
}
```
Use Comparator
```
import java.util.*;

public class Main {
    public static void main(String[] args) {
        ArrayList<Student> list = new ArrayList<>();

        list.add(new Student(22, "Rahul"));
        list.add(new Student(20, "Amit"));
        list.add(new Student(25, "Neha"));

        // Sort by age
        Collections.sort(list, new Comparator<Student>() {
            public int compare(Student s1, Student s2) {
                return s1.age - s2.age;
            }
        });

        for(Student s : list){
            System.out.println(s.name + " " + s.age);
        }
    }
}
```
## Key Points

Comparator = external sorting logic

Method: compare(obj1, obj2)

Returns:

 0 → equal 
 . >0 → swap

 <0 → no swap

## Sort Integer ArrayList
```
import java.util.*;

public class Main {
    public static void main(String[] args) {

        ArrayList<Integer> list = new ArrayList<>();
        list.add(40);
        list.add(10);
        list.add(30);

        // Descending order using Comparator
        Collections.sort(list, (a, b) -> b - a);

        System.out.println(list);
    }
}
```
output=[40, 30, 10]

#Sort Custom Object
```
class Student {
    int age;
    String name;

    Student(int age, String name) {
        this.age = age;
        this.name = name;
    }
}
```
```
import java.util.*;

public class Main {
    public static void main(String[] args) {

        ArrayList<Student> list = new ArrayList<>();

        list.add(new Student(22, "Rahul"));
        list.add(new Student(20, "Amit"));
        list.add(new Student(25, "Neha"));

        // Sort by age (ascending)
        list.sort((s1, s2) -> s1.age - s2.age);

        for (Student s : list) {
            System.out.println(s.name + " " + s.age);
        }
    }
}
```
### lodic easy Sort by Name
```
list.sort((s1, s2) -> s1.name.compareTo(s2.name));
```
# Link List
Linked List is a collection of elements where each node is connected to the next one using a link

## ex=
```

public class Test {
public static void main(String[] args) {

 // Create empty train
LinkedList<Integer> linkedList = new LinkedList<>();

// Add compartments
linkedList.add(1);        // [1]
linkedList.add(2);        // [1, 2]
linkedList.add(3);        // [1, 2, 3]

// Get element at index 2 → returns 3
linkedList.get(2);        // O(n) - slow, must travel node by node

 // Add at end and front
 linkedList.addLast(4);    // [1, 2, 3, 4]   O(1) fast!
 linkedList.addFirst(0);   // [0, 1, 2, 3, 4] O(1) fast!
 // Peek first and last
 linkedList.getFirst();    // returns 0
  linkedList.getLast();     // returns 4

        // Print list
        System.out.println(linkedList); // [0, 1, 2, 3, 4]

        // Remove all EVEN numbers
        linkedList.removeIf(x -> x % 2 == 0); // removes 0, 2, 4

        System.out.println(linkedList); // [1, 3]

        // LinkedList of Strings
        LinkedList<String> animals = new LinkedList<>(
            Arrays.asList("Cat", "Dog", "Bird")
        );
        System.out.println(animals); // [Cat, Dog, Bird]
    }
}
```
# Vector
A Vector is a dynamic array in Java that can grow or shrink in size automatically
-It is part of the java collection framework
-It is similar to ArrayList, but:

Vector is synchronized (thread-safe)
ArrayList is not synchronized

##### How to Create Vector
```
import java.util.Vector;

Vector<Integer> v = new Vector<>();
```
## Basic Operations
#### 1. Add Elements
```
v.add(10);
v.add(20);
v.add(30);
```

### 2. Access Elements
```
system.out println(v.get(0)); //10
```

### 3. Update Element
```
v.set(1,25);//replace 20 with 25
```
### 4. Remove Element
```
v.remove(2);//remove30
```
### 5.Size
```
System.out.println(v.size());//number of element
```
### 6. Traversal
```
for(int i:v){
    System.out.println(i);
}
```
### ex=
```
import java.util.Vector;
public class Vectorclass{
    public static void main(String[] args) {
        Vector<Integer>v=new Vector<>();
        v.add(10);
        v.add(20);
        v.add(30);
        System.out.println(v);
        v.remove(1);
        System.out.println(v);  
    }
}
```
# Stack

-A Stack is a linear data structure that follows:

-LIFO (Last In First Out)

-push means add the element 

-pop means delete the element

Ex=
```
import java.util.LinkedList;
import java.util.Stack;
public class Stackclass {
    public static void main(String[] args) { 
       Stack <Integer>s=new Stack<>();
       s.push(1);
       s.push(2);
       s.push(3);
       s.push(4);
       s.push(5);
      // s.pop();
       System.out.println(s);
         Integer removedElement = s.pop();
System.out.println(s);
        Integer peek = s.peek();
        System.out.println(peek);
        System.out.println(s.isEmpty());
        System.out.println(s.size());
        int search=s.search(1);
        System.out.println(search);
        
         //Linklist as a stack 
        LinkedList<Integer> l=new LinkedList<>();
                      l.addLast(1);
                      l.addLast(2);
                      l.addLast(3);
                      l.getLast();//peek
                      l.removeLast();//pop
                      l.size();
                      l.isEmpty();
    }   
}
```
# map
map in a java is used to store kay-value pair
- each key is unic and value can repeat
- no duplicate keys allowed 

1. Creating Map
```
Map<Integer, String> students = new HashMap<>();
```
Using HashMap for storage

2. Adding Data
```
students.put(101, "Rahul");
```
3. Getting Value
```
students.get(102);
```
4. Checking Key
```
students.containsKey(101);
```
5. Removing Data
```
students.remove(103);
```
6. Looping Through Map
```
for (Map.Entry<Integer, String> entry : students.entrySet())
```
- entry.getKey() → key
- entry.getValue() → value

# internal Structure OF Hashmap

Syntax
```
HashMap<KeyType, ValueType> map = new HashMap<>();
```
```
HashMap<Integer, String> map = new HashMap<>();
```
Example
```
import java.util.*;

public class HashMapExample {
    public static void main(String[] args) {

        HashMap<Integer, String> map = new HashMap<>();

        // Adding elements
        map.put(1, "Apple");
        map.put(2, "Banana");
        map.put(3, "Mango");

        // Accessing value
        System.out.println(map.get(2)); // Banana

        // Checking key
        System.out.println(map.containsKey(1)); // true

        // Removing element
        map.remove(3);

        // Printing all
        for (Map.Entry<Integer, String> e : map.entrySet()) {
            System.out.println(e.getKey() + " : " + e.getValue());
        }
    }
}
```
Output=Banana
true
1 : Apple
2 : Banana

## linkedHashMap

order can maintain

### Used
When you want fast access + order maintained
Example: displaying data in the same order it was inserted

Syntax
```
LinkedHashMap<KeyType, ValueType> map = new LinkedHashMap<>();
```
```
LinkedHashMap<Integer, String> map = new LinkedHashMap<>();
```
ex=
```
import java.util.*;

public class LinkedHashMapExample {
    public static void main(String[] args) {

        LinkedHashMap<Integer, String> map = new LinkedHashMap<>();

        map.put(1, "Apple");
        map.put(3, "Mango");
        map.put(2, "Banana");

        // Printing map
        for (Map.Entry<Integer, String> e : map.entrySet()) {
            System.out.println(e.getKey() + " : " + e.getValue());
        }
    }
}
```
output
```
1 : Apple
3 : Mango
2 : Banana
```
Example=
```
LinkedHashMap<Integer, String> map = new LinkedHashMap<>();

map.put(1, "A");
map.put(3, "C");
map.put(2, "B");

System.out.println(map);
```
output
```
{1=A, 3=C, 2=B}
```
### WeekHashMap
is a special Map implementation where keys are stored using weak references
- If a key has no strong reference, it can be removed automatically by Garbage collection
- his makes it useful for memory-sensitive applications

Example=
```
import java.util.*;

public class WeakHashMapExample {
    public static void main(String[] args) {

        WeakHashMap<String, String> map = new WeakHashMap<>();

        String key1 = new String("A");
        String key2 = new String("B");

        map.put(key1, "Apple");
        map.put(key2, "Banana");

        System.out.println("Before GC: " + map);

        key1 = null; // removing strong reference

        System.gc(); // request garbage collection

        System.out.println("After GC: " + map);
    }
}
```
Output=
```
Before GC: {A=Apple, B=Banana}
After GC: {B=Banana}
```
## Comparable Interface
- Comparable is a interface in java used to define natural sorting order of object

- comparable are used to sort object automatically

ex=
```
import java.util.*;

class Student implements Comparable<Student> {
    int marks;
    String name;

    Student(int marks, String name) {
        this.marks = marks;
        this.name = name;
    }

    public int compareTo(Student s) {
        return this.marks - s.marks; // ascending order
    }
}

public class Main {
    public static void main(String[] args) {
        List<Student> list = new ArrayList<>();

        list.add(new Student(80, "A"));
        list.add(new Student(60, "B"));
        list.add(new Student(90, "C"));

        Collections.sort(list);

        for (Student s : list) {
            System.out.println(s.marks + " " + s.name);
        }
    }
}
```
output=
```
60 B
80 A
90 C
```
## SortedMap
is a map that maintains its keys in a sorted order.

## TreeMap
is a implementation of the sortedMap

By default, a TreeMap uses the natural ordering of its keys

```
import java.util.*;

public class SortedMapDemo {
    public static void main(String[] args) {

        SortedMap<Integer, String> map = new TreeMap<>((a, b) -> b - a);

        map.put(91, "Vivek");
        map.put(99, "Shubham");
        map.put(78, "Mohit");
        map.put(77, "Vipul");

        System.out.println(map);

        System.out.println(map.firstKey());
        System.out.println(map.lastKey());
        System.out.println(map.headMap(91)); // exclude 91
        System.out.println(map.tailMap(91)); // include 91
    }
}
```
Output=
```
{99=Shubham, 91=Vivek, 78=Mohit, 77=Vipul}
99
77
{99=Shubham}
{91=Vivek, 78=Mohit, 77=Vipul}
```
### NavigableMap

NavigableMap is an interface that extends SortedMap and provides navigation methods to search keys easily

-example=
```
import java.util.*;

public class NavigableMapDemo {
    public static void main(String[] args) {

        NavigableMap<Integer, String> navigableMap = new TreeMap<>();

        navigableMap.put(1, "One");
        navigableMap.put(5, "Five");
        navigableMap.put(3, "Three");

        System.out.println(navigableMap);
        System.out.println(navigableMap.lowerKey(4));
        System.out.println(navigableMap.ceilingKey(3));
        System.out.println(navigableMap.higherEntry(3));
    }
}
```
Output=
```
{1=One, 3=Three, 5=Five}
3
3
5=Five
```
## Hashtable

Hashtable is a class in Java used to store key-value pairs

It is part of the Map interface

Synchronized (Thread-safe)  Safe for multi-threading

 No null key or value allowed

 slower than HashMap

 example=
 ```
 import java.util.Hashtable;

public class HashtableDemo {
    public static void main(String[] args) {

        // Create Hashtable
        Hashtable<Integer, String> hashtable = new Hashtable<>();

        // Adding elements
        hashtable.put(1, "Apple");
        hashtable.put(2, "Banana");
        hashtable.put(3, "Cherry");

        // Print Hashtable
        System.out.println(hashtable);

        // Get value
        System.out.println("Value for key 2: " + hashtable.get(2));

        // Check key existence
        System.out.println("Does key 3 exist? " + hashtable.containsKey(3));

        // Remove element
        hashtable.remove(1);

        // Print after removal
        System.out.println("After removing key 1: " + hashtable);
    }
}
```
output
```
{3=Cherry, 2=Banana, 1=Apple}
Value for key 2: Banana
Does key 3 exist? true
After removing key 1: {3=Cherry, 2=Banana}
```
## ConcurrentHashMap

ConcurrentHashMap is a class in Java used to store key-value pairs in a thread-safe way without locking the whole map

example=
```
import java.util.concurrent.ConcurrentHashMap;

public class ConcurrentHashMapDemo {
    public static void main(String[] args) {

        // Create ConcurrentHashMap
        ConcurrentHashMap<Integer, String> map = new ConcurrentHashMap<>();

        // Adding elements
        map.put(1, "Apple");
        map.put(2, "Banana");
        map.put(3, "Cherry");

        // Print map
        System.out.println("Initial Map: " + map);

        // Get value
        System.out.println("Value for key 2: " + map.get(2));

        // putIfAbsent (only adds if key not present)
        map.putIfAbsent(2, "Mango");
        map.putIfAbsent(4, "Orange");

        System.out.println("After putIfAbsent: " + map);

        // Remove element
        map.remove(1);

        System.out.println("After removal: " + map);
    }
}
```
```
Initial Map: {1=Apple, 2=Banana, 3=Cherry}
Value for key 2: Banana
After putIfAbsent: {1=Apple, 2=Banana, 3=Cherry, 4=Orange}
After removal: {2=Banana, 3=Cherry, 4=Orange}
```
## Immutable Map

An Immutable Map is a map that cannot be modified after creation

 You cannot add new elements

 You cannot update values

 You cannot remove elements

 Example=
 ```
 import java.util.*;

public class ImmutableMapDemo {
    public static void main(String[] args) {

        // Normal mutable map
        Map<String, Integer> map1 = new HashMap<>();
        map1.put("A", 1);
        map1.put("B", 2);

        // Unmodifiable map (read-only)
        Map<String, Integer> map2 = Collections.unmodifiableMap(map1);
        System.out.println(map2);

        // This will throw exception
        // map2.put("C", 3);

        // Immutable map using Map.of()
        Map<String, Integer> map3 = Map.of(
                "Shubham", 98,
                "Vivek", 89
        );

        System.out.println(map3);

        // This will also throw exception
        // map3.put("Akshit", 88);
    }
}
```
```
{A=1, B=2}
{Shubham=98, Vivek=89}
```
## EnumMap

is a specialized Map implementation used when keys are of enum type only

example=
```
import java.util.*;

public class EnumMapDemo {

    // Define enum
    enum Day {
        MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY
    }

    public static void main(String[] args) {

        // Create EnumMap
        EnumMap<Day, String> map = new EnumMap<>(Day.class);

        // Adding elements
        map.put(Day.MONDAY, "Work");
        map.put(Day.TUESDAY, "Gym");
        map.put(Day.WEDNESDAY, "Study");

        // Print map
        System.out.println("EnumMap: " + map);

        // Access value
        System.out.println("Activity on Tuesday: " + map.get(Day.TUESDAY));

        // Remove element
        map.remove(Day.MONDAY);

        System.out.println("After removal: " + map);
    }
}
```
```

EnumMap: {MONDAY=Work, TUESDAY=Gym, WEDNESDAY=Study}
Activity on Tuesday: Gym
After removal: {TUESDAY=Gym, WEDNESDAY=Study}
```
## ConcurrentSkipListMap

ConcurrentSkipListMap is a thread-safe, sorted map in Java

Example=
```
import java.util.concurrent.ConcurrentSkipListMap;

public class SkipListMapDemo {
    public static void main(String[] args) {

        // Create map
        ConcurrentSkipListMap<Integer, String> map =
                new ConcurrentSkipListMap<>();

        // Add elements
        map.put(3, "Cherry");
        map.put(1, "Apple");
        map.put(2, "Banana");

        // Print map (sorted)
        System.out.println("Map: " + map);

        // First & Last key
        System.out.println("First Key: " + map.firstKey());
        System.out.println("Last Key: " + map.lastKey());

        // Remove element
        map.remove(2);

        System.out.println("After removal: " + map);
    }
}
```
output=
```
Map: {1=Apple, 2=Banana, 3=Cherry}
First Key: 1
Last Key: 3
After removal: {1=Apple, 3=Cherry}
```
## Iterator
is an interface used to iterate elements of a collection one by one

Example=
```
import java.util.*;

public class IteratorDemo {
    public static void main(String[] args) {

        List<String> list = new ArrayList<>();
        list.add("Apple");
        list.add("Banana");
        list.add("Cherry");

        Iterator<String> it = list.iterator();

        while (it.hasNext()) {
            String value = it.next();

            // Remove element during iteration
            if (value.equals("Banana")) {
                it.remove();
            }

            System.out.println(value);
        }

        System.out.println("After removal: " + list);
    }
}
```
output
```
Apple
Banana
Cherry
After removal: [Apple, Cherry]
```
## Set
do not have duplicate element

Unordered or ordered
### Types of Set
-HashSet=
Uses hash table
 No order maintained
 Allows one null
 ### LinkedHashSet=
Maintains insertion order
Uses hash table + linked list
 Allows one null
 ## TreeSet
 Stores elements in sorted order
Uses Red-Black Tree
 Does NOT allow null
 example=
 ```

 import java.util.*;

public class SetDemo {
    public static void main(String[] args) {

        Set<String> set = new HashSet<>();

        // Add elements
        set.add("Apple");
        set.add("Banana");
        set.add("Apple"); // Duplicate

        System.out.println("Set: " + set);

        // Check element
        System.out.println("Contains Banana: " + set.contains("Banana"));

        // Remove element
        set.remove("Apple");

        System.out.println("After removal: " + set);
    }
}
```
output=
```
Set: [Apple, Banana]
Contains Banana: true
After removal: [Banana]
```
