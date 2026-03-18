# Java Method Tracing Practice — Answer Key

---

## Problem 1

### (1) `wham(-1);`
```text
wham:-1
wham:-1
```

### (2) `glorb(2);`
```text
glorb:2
wham:3
glorb:1
bleep:-1
bleep:-1
glorb:1
wham:3
glorb:2
```

### (3) `bleep(2);`
```text
bleep:2
glorb:1
bleep:-1
bleep:-1
glorb:1
bleep:2
```

---

## Problem 2

### (1) `System.out.println(bibbity(5, 3));`
```text
3
3
```

### (2) `System.out.println(boo(-1));`
```text
Q
2
```

### (3) `System.out.println(babbity(3));`
```text
2
2
2
2
```

---

## Problem 3

### (1) `blue(1);`
```text
B1
G0
G0
B1
```

### (2) `red(3);`
```text
R3
B1
G0
G0
B1
R3
```

### (3) `green(2);`
```text
G2
G2
```

---

## Problem 4

### (1) `System.out.println(alpha(1));`
```text
alpha 1
even
0
2
```

### (2) `System.out.println(beta(2));`
```text
even
2
4
```

### (3) `System.out.println(gamma(3));`
```text
odd
alpha 2
odd
alpha 0
1
3
```

---

## Problem 5

### (1) `System.out.println(f(2, 2));`
```text
same
3
```

### (2) `System.out.println(h(1));`
```text
diff
H
1
```

### (3) `System.out.println(h(4));`
```text
diff
3
2
```
