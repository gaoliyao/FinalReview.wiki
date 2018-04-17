## Overview
![](https://i1.wp.com/w3processing.com/java/images/operators.png)

## Usages
#### Bitwise and Bit shift operators
Bitwise and Bit shift operators stand for ^, &, |, >>, <<, ~.
```java
public static void main(String args[]) {
      int a = 60;	/* 60 = 0011 1100 */
      int b = 13;	/* 13 = 0000 1101 */
      int c = 0;

      c = a & b;        /* 12 = 0000 1100 */
      System.out.println("a & b = " + c );

      c = a | b;        /* 61 = 0011 1101 */
      System.out.println("a | b = " + c );

      c = a ^ b;        /* 49 = 0011 0001 */
      System.out.println("a ^ b = " + c );

      c = ~a;           /*-61 = 1100 0011 */
      System.out.println("~a = " + c );

      c = a << 2;       /* 240 = 1111 0000 */
      System.out.println("a << 2 = " + c );

      c = a >> 2;       /* 15 = 1111 */
      System.out.println("a >> 2  = " + c );

      c = a >>> 2;      /* 15 = 0000 1111 */
      System.out.println("a >>> 2 = " + c );
   }
```


#### The Arithmetic Operators
The Arithmetic Operators stand for +-*/%
```java
public static void main (String[] args) {

        int result = 1 + 2;
        // result is now 3
        System.out.println("1 + 2 = " + result);
        int original_result = result;

        result = result - 1;
        // result is now 2
        System.out.println(original_result + " - 1 = " + result);
        original_result = result;

        result = result * 2;
        // result is now 4
        System.out.println(original_result + " * 2 = " + result);
        original_result = result;

        result = result / 2;
        // result is now 2
        System.out.println(original_result + " / 2 = " + result);
        original_result = result;

        result = result + 8;
        // result is now 10
        System.out.println(original_result + " + 8 = " + result);
        original_result = result;

        result = result % 7;
        // result is now 3
        System.out.println(original_result + " % 7 = " + result);
    }
```

#### The Unary Operators
The Unary Operators stand for ++, --, !.
```java
public static void main(String[] args) {

        int result = +1;
        // result is now 1
        System.out.println(result);

        result--;
        // result is now 0
        System.out.println(result);

        result++;
        // result is now 1
        System.out.println(result);

        result = -result;
        // result is now -1
        System.out.println(result);

        boolean success = false;
        // false
        System.out.println(success);
        // true
        System.out.println(!success);
    }
```

#### The Relational Operators
The Relational Operators stand for ==, >=...
```java
public static void main(String[] args) {
	int x = 10;
	int y = 20;

	boolean result = x == y;

	System.out.println("x == y? " + result);

	result = x != y;

	System.out.println("x != y? " + result);

	result = x > y;

	System.out.println("x > y? " + result);

	result = x >= y;

	System.out.println("x >= y? " + result);

	result = x < y;

	System.out.println("x < y? " + result);

	result = x <= y;

	System.out.println("x <= y? " + result);
}
```

#### The Conditional operators
The Relational Operators stand for ==, !=
```java
public static void main(String[] args) {
	int x = 10;
	int y = 20;

	boolean result = x == y;

	System.out.println("x == y? " + result);

	result = x != y;

	System.out.println("x != y? " + result);

	result = x > y;

	System.out.println("x > y? " + result);

	result = x >= y;

	System.out.println("x >= y? " + result);

	result = x < y;

	System.out.println("x < y? " + result);

	result = x <= y;

	System.out.println("x <= y? " + result);
}
```