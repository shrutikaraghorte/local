## String
String is a sequence of character

- String are immutable in java
- It cantain method that can perform certain opration on strings.( concat(),equals(),length()etc..)

#### THere are two way to create String object
1)String literal=
ex= String a="ankit";
2)new keyword=
String b= new String("ankit");

#### common String method in java
1)Length()
- return no of character
```
String s = "Hello";
s.length();   // 5
```
2)charAt(int index)
return character at given position
```
s.charAt(1);  // 'e'
```
3)toUpperCase()
convert to uppercase
```
s.toUpperCase();  // "HELLO"
```
4)toLowerCase()
canvert to lowecase
```
s.toLowerCase();  // "hello"
```
5)equals(String another)
compares content
```
"Java".equals("java"); // false
```
6)equalsIgnoreCase(String another)
compare ignoring case
```
"Java".equalsIgnoreCase("java"); // true
```
7)concat(String str)
Joins two strings
```
"Hello".concat(" World"); // "Hello World"
```
8)substring(int begin, int end)
extract part of String
```
"Hello".substring(1,4); // "ell"
```
9)trim()
Removes leading and trailing spaces
```
"  Hi  ".trim(); // "Hi"
```
10)contains(CharSequence s)
cheack if string contains a value
```
"Java".contains("av"); // true
```
11)replace(chr old, char new)
```
"Java".replace('a','o'); // "Jovo"
```
12)startsWith(String prefix)
cheack starting text
```
"Java".startsWith("Ja"); // true
```
13)endsWith(String suffix)
```
"Java".endsWith("va"); // true
```
14)indexOf(String str)
returns index of first occurrence
```
"Java".indexOf("a"); // 1
```
