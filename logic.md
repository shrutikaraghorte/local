1)#Even $ odd 

```
import java.util.Scanner;
public class EvenOdd {
    public static void main(String[] args) {
    Scanner sc = new Scanner(System.in);
    System.out.print("Enter number: ");
    int num = sc.nextInt();

        if (num % 2 == 0) {
            System.out.println("Even");
        } else {
            System.out.println("Odd");
        }
    }
}
```
2)Find Largest of 3 Numbers

```
import java.util.Scanner;
public class LargestNumber {
    public static void main(String[] args) {
     Scanner sc = new Scanner(System.in);

        int a = sc.nextInt();
        int b = sc.nextInt();
        int c = sc.nextInt();

        if (a >= b && a >= c) {
            System.out.println("Largest: " + a);
        } else if (b >= c && b>=a) {
            System.out.println("Largest: " + b);
        } else {
            System.out.println("Largest: " + c);
        }
    }
}
```
3)Factorial of a Number
```
import java.util.Scanner;

public class Factorial {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        int n = sc.nextInt();
        int fact = 1;

        for (int i = 1; i <= n; i++) {
            fact = fact * i;
        }

        System.out.println("Factorial: " + fact);
    }
}
```
4)Bubble Sort
public class BubbleSortEasy {
    public static void main(String[] args) {

    int arr[] = {5, 3, 2, 4, 1};

    for (int i = 0; i < arr.length - 1; i++) {
    for (int j = 0; j < arr.length - 1; j++) {

    if (arr[j] > arr[j + 1]) {
            int temp = arr[j];
            arr[j] = arr[j + 1];
            arr[j + 1] = temp;
             }

        }
        }

        for (int i = 0; i < arr.length; i++) {
            System.out.print(arr[i] + " ");
     }
    }
}
```
5)reverse String
```
public class ReverseStringEasy {
    public static void main(String[] args) {

    String str = "hello";

    for (int i = str.length() - 1; i >= 0; i--) {
    System.out.print(str.charAt(i));
    }
    }
}
```
logic for no canvert inti tring
```
String s= String.valueOf(n);
```
