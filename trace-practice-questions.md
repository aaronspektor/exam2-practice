# Java Method Tracing Practice

## Instructions
For each prompt, write **exactly** what is printed to the console, in order.
---

## Problem 1

```java
public static void bleep(int x){
    System.out.println("bleep:" + x);
    if (x > 0){
        glorb(x - 1);
    }
    System.out.println("bleep:" + x);
}

public static void glorb(int y){
    System.out.println("glorb:" + y);
    if (y % 2 == 0){
        wham(y + 1);
    } else {
        bleep(y - 2);
    }
    System.out.println("glorb:" + y);
}

public static void wham(int z){
    System.out.println("wham:" + z);
    if (z > 1){
        glorb(z - 2);
    }
    System.out.println("wham:" + z);
}
```

### (1)
```java
wham(-1);
```

### (2)
```java
glorb(2);
```

### (3)
```java
bleep(2);
```

---

## Problem 2

```java
public static int bibbity(int a, int b){
    if (a < b){
        System.out.println(a);
        return b - a;
    } else {
        System.out.println(b);
        return a - b + 1;
    }
}

public static int babbity(int a){
    int x = boo(a);
    System.out.println(x);
    int y = bibbity(a, x);
    return y;
}

public static int boo(int a){
    if (a <= 0){
        System.out.println("Q");
        return 2;
    }
    int out = bibbity(a, 2);
    return out;
}
```

### (1)
```java
System.out.println(bibbity(5, 3));
```

### (2)
```java
System.out.println(boo(-1));
```

### (3)
```java
System.out.println(babbaty(3));
```

---

## Problem 3

```java
public static void red(int n){
    System.out.println("R" + n);
    if (n > 1){
        blue(n - 2);
    }
    System.out.println("R" + n);
}

public static void blue(int n){
    System.out.println("B" + n);
    if (n >= 0){
        green(n / 2);
    }
    System.out.println("B" + n);
}

public static void green(int n){
    System.out.println("G" + n);
    if (n == 1){
        red(n - 1);
    }
    System.out.println("G" + n);
}
```

### (1)
```java
blue(1);
```

### (2)
```java
red(3);
```

### (3)
```java
green(2);
```

---

## Problem 4

```java
public static int alpha(int a){
    System.out.println("alpha " + a);
    if (a == 0){
        return 1;
    }
    return beta(a - 1);
}

public static int beta(int a){
    int val = gamma(a);
    System.out.println(val);
    return val + 2;
}

public static int gamma(int a){
    if (a % 2 == 0){
        System.out.println("even");
        return a;
    } else {
        System.out.println("odd");
        return alpha(a - 1);
    }
}
```

### (1)
```java
System.out.println(alpha(1));
```

### (2)
```java
System.out.println(beta(2));
```

### (3)
```java
System.out.println(gamma(3));
```

---

## Problem 5

```java
public static int f(int a, int b){
    if (a == b){
        System.out.println("same");
        return a + 1;
    }
    System.out.println("diff");
    return a + b;
}

public static int g(int a){
    int x = f(a, 1);
    System.out.println(x);
    return x - 1;
}

public static int h(int a){
    if (a > 2){
        int out = g(a - 2);
        return out;
    } else {
        int out = f(a, 0);
        System.out.println("H");
        return out;
    }
}
```

### (1)
```java
System.out.println(f(2, 2));
```

### (2)
```java
System.out.println(h(1));
```

### (3)
```java
System.out.println(h(4));
```
