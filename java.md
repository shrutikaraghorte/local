# Java
   - java is object oriented programing laguage which is used to buid the application
## there are four majar piller
### Abtraction
#hiding implementational details and showing only the essential features.Done using class and interface

    - We can achive a abstraction by two type 
        1. By using abstract class
        2. By using a Interface

 ```
 ex=  abstraction class Shape{
    abstraction void draw();
    void color(){
        System.out.println("pink");
    }
 } 

  class Circle extends Shape{
    @override
    void draw(){
        System.out.println("Drawing");
    }
  }

  public class Test{
    public ststic void main (String[]args){
          Shape s=new circle();
                s.draw();
                s.color();
    }
  }
 
 ```
 interface Car{
    void run();
 }

 class Bird implements Car{
    public void run(){
        System.out.println("runing");
    }
 }

 ````     
---
### Incapsulation
    - Is a wraping a variable and method in a single unit 
    - We use incapsulation for data security
    - We can achive encapsulation by using a access modifire

    -There are 4 type of access modifire 
        1. public 
        2. private
        3. final
        4. default

     ex=class Bank{
        private int balance;

        public void setBalance(int b){
            balance b;
        }
        public int getBalance(){
            return balance;
        }
        public ststic void main(String[]args){
            Bank b=new bank ();
                b.setBalence(50000);
                System.out.println(b.getBalance());
        }
     }   

### Polymorfism
 - Polymorfism means a same name with different parameter
    - There are a 2 type of polymorfism 

 ## 1. overriding 
         - overrinding means, when a child class is not s    satisfied with a parent class implimentation then we use a overrinding
     ex=
     class Parent{
        void show(){
            System.out.println("parent");
        }
     }

     class Child extends parent{
        @overriding
        void show(){
            System.out.println("child");
        }
     }


 ## 2. overloading
         - overloading is a same name with a with a different parameter 

    Ex=       class Math{
            int add(int a, int b){
                return a+b;
            }
             int add(int a,int b,int c){
                return a+b+c;
             }   
            }
         


        

### Inheritance 
    - Means a child class impliments a parant class methodes
```
//parent class
```

    class Animal{
         String name="Dog";

         void eat(){
            System.out.println("This animal ");
         }
    }

```  
//child class
```
    class Dog extends Animal{
        void sound(){
            System.out.println("this is sound")
        }
    }

  ```
    public class Test{
        public Ststic void main (String []args){
            Dog d=new Dog();
                 d.eat();
                 d.sound();
        }
    }
    
  