### Sorting
- Sorting means arranging a collection of items in a specific orde

1) Bubble sort
- Bubble sort is a method of sorting where we repeatedly compare two nearby numbers and swap them
EX=
- Assending order
```
public class BubbleSortEasy {
    public static void main(String[] args) {
        int[] arr = {5, 2, 9, 1};

        // Bubble Sort
        for (int i = 0; i < arr.length; i++) {
            for (int j = 0; j < arr.length - 1; j++) {
                if (arr[j] > arr[j + 1]) {
                    // swap
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                }
            }
        }

        // Print sorted array
        for (int num : arr) {
            System.out.print(num + " ");
        }
    }
}
```
output=
```
1 2 5 9
```
Desecending
```
public class DescendingBubbleSort {
    public static void main(String[] args) {
        int[] arr = {5, 2, 9, 1};

        for (int i = 0; i < arr.length; i++) {
            for (int j = 0; j < arr.length - 1; j++) {
                if (arr[j] < arr[j + 1]) { // change here
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                }
            }
        }

        for (int num : arr) {
            System.out.print(num + " ");
        }
    }
}
```
Output=
```
9 5 2 1
```
#### note
- Ascending: swap if > left 
- Descending: swap if < right

## Selection sort
Selection sort is a sorting algorithm that repeatedly finds the smallest element from the unsorted part of a list and place it at the beginning
- example=
```
public class SelectionSortExample {
    public static void main(String[] args) {
        int[] arr = {64, 25, 12, 22, 11};

        int n = arr.length;

        // Selection Sort
        for (int i = 0; i < n - 1; i++) {
            int minIndex = i;

            // Find the smallest element in remaining array
            for (int j = i + 1; j < n; j++) {
                if (arr[j] < arr[minIndex]) {
                    minIndex = j;
                }
            }

            // Swap the found minimum element with first element
            int temp = arr[minIndex];
            arr[minIndex] = arr[i];
            arr[i] = temp;
        }

        // Print sorted array
        System.out.println("Sorted array:");
        for (int num : arr) {
            System.out.print(num + " ");
        }
    }
}
```
output=
```
Sorted array:
11 12 22 25 64
```
##Descending=
```
public class SelectionSortDescending {
    public static void main(String[] args) {
        int[] arr = {64, 25, 12, 22, 11};

        int n = arr.length;

        // Selection Sort (Descending)
        for (int i = 0; i < n - 1; i++) {
            int maxIndex = i;

            // Find the largest element in remaining array
            for (int j = i + 1; j < n; j++) {
                if (arr[j] > arr[maxIndex]) {
                    maxIndex = j;
                }
            }

            // Swap
            int temp = arr[maxIndex];
            arr[maxIndex] = arr[i];
            arr[i] = temp;
        }

        // Print sorted array
        System.out.println("Sorted array (Descending):");
        for (int num : arr) {
            System.out.print(num + " ");
        }
    }
}
```
outpur=
```
Sorted array =
64 25 22 12 11
```
- logic of code
- Ascending: arr[j] < arr[minIndex]
- Ascending: arr[j] < arr[minIndex]

## Insertion sort=
It takes one element at a time and puts it in the correct place in the already sorted part of the list.
exaple
```
public class InsertionSortExample {
    public static void main(String[] args) {
        int[] arr = {64, 25, 12, 22, 11};

        int n = arr.length;

        // Insertion Sort
        for (int i = 1; i < n; i++) {
            int key = arr[i];
            int j = i - 1;

            // Move elements greater than key one position ahead
            while (j >= 0 && arr[j] > key) {
                arr[j + 1] = arr[j];
                j--;
            }

            arr[j + 1] = key;
        }

        // Print sorted array
        System.out.println("Sorted array:");
        for (int num : arr) {
            System.out.print(num + " ");
        }
    }
}
```
Sorted array:
11 12 22 25 64
```
### Merge Sort
- divide the array
- merge parts to create a sirted array

Example=
```





