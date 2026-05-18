### Java8
-concise and minimal code
-to utilize functional programing benefits in java,java 8 came
-but dtill it is OOp languge

## Feature of java8
1) Lambda Expression=
 - Lambda expression is an anonymous function
 - not having any name 
 - not having any return type
 - not having modifier.
 Ex=
 ```
 private int getStringLength(String str){
    return str.length();
 }
 ```
 canvert=
 ```
 (String str)->{
    return str.length()
 }
 ```
 
 2)Use type inference compiler guess the situation or contex.
 ```
 private void add(int a,int b){
    System.out.println(a+b);
 }

 ## convert to
 (int a,int b) -> {
    System.out.println(a+b);
 }

 ## convert to
 (a,b) ->{
    System.out.println(a+b);
 }
 ```
 ### Functional Interfaces
 - An interface with only one abstract method
 - interface referance can be used to hold lambda expression

 ```
 @FunctionalInterface
interface Demo {
    void show();
}

public class Test {
    public static void main(String[] args) {

        Demo d = () -> System.out.println("Hello");

        d.show();
    }
}
```
output=
```
Hello
```




2) Strim API=
The Stream API  is used to process collections  in a functional and declarative way
- A Stream is not a data structure It is a flow of data from a source  that you can process step by step

example=
```
public class Test {

public static void main(String[] args) {

// imperative approach

int[] array = {1, 2, 3, 4, 5};

int sum = 0;

for (int i = 0; i < array.length; i++) {

if (array[i] % 2 == 0) {

sum += array[i];

}

}

// stream

int[] array2 = {1, 2, 3, 4, 5};

int sum2=Arrays.stream(array2).filter(n -> n % 2 == 0);

}
```

3) Date and Time API=
- A Date and Time API is a tool that provides current date, time, and timezone information to applications

