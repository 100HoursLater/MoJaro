# rules of MoJaro

## Operators
-----
### Assignment
Assignment goes right to left in all cases 
- `int x = 10;` integer x has 10 
- ` int o = fn fuction() {// do something}>.return;` integer o now has the return value of the function

------

### Comparison
 Comparison has an implicit boolean
```
int x = 10; 
if (x == 10) {} // this return true and the block continues 

int y = 1;

if (y == 2) {} // this returns false and escapes the whole if block (if not if else or just else is present)
```

-----
### Addition
Addition operator (+) has one main purpose and one side purpose: 
- **Main:** *Adding two values together*
- **Side:** *chaining in property structs (or chaining in general)*

Main: 
```
int i = 10;
int p = 10;

i + p // = 20
```
Side:
```
// name property struct 
struct O* Property((Prop_Name)+(MyClass)=>{
  (void)->/*Some value and operation*/;
});
```



------

### Subtraction 
Subtraction operator (-) has one purpose and that is to take a one number away from another
```
int i = 10; 
int p = 5; 

i - p // = 5
```

-----

### multiply 
Multiplication operator (*) has one purpose and that is to multiply two values together
```
int i = 10;
int p = 3; 

i * p // (10+10+10) = 30 
```

-----

### division 
Division operator (/) has one purpose and that is to divide a value using another value 
```
int i = 6; 
int p = 2;

i / p // = 3 
```

-----
### More than 
More than operator (>) has one purpose that is to ask whether a value is more than another value
```
int i = 10; 
int p = 15; 

if (p > i) {} // true
```

------

### Less than 
Less than operator (<) has one purpose that is to ask whether a value is less than another value 
```
int i = 10; 
int p = 15; 
if (i < p) {} // true
```

-----

### More than equals
More than equals operator (>=) has one purpose that is to ask whether a value is more than or equal to another value
```
int i = 10; 
int p = 15; 

if (p >= i) {} // true
```

------

### Less than equals
Less than operator (<=) has one purpose that is to ask whether a value is less than or equal to another value 
```
int i = 10; 
int p = 15; 
if (i <= p) {} // true
```

-----

### Boolean AND 
Logical/Boolean AND (&&) has one purpose, that is to ask whether two values are false or true 

```
bool i = true;
bool p = true;

if (i && p) {} // true
```
-----

### Bitwise AND
Bitwise AND (&) has one purpose, and that is two ask if two values are 1 or 0 
```
int i = 0; 
int p = 0; 

if (i & p) {} // false/0
```
------

### Boolean OR 
Logical/Boolean OR (||) has one purpose, and that is to ask whether at least one of the two values is true 
```
bool i = true;
bool p = false;
if (i || p) {} // true
```
------

### Bitwise OR 
Bitwise OR (|) has one purpose, to ask whether at least one of two values is 1 
```
int i = 1; 
int p = 0;

if (i | p) {} // true 
```

-----

### Modulo 
Modulo Operator (%) has one purpose, has the same sign as the dividend
```
-10 % 3 = -1
```

-----

### Causal/Access Pointer
 Access Pointer (->) has one purpose and it's the same as dot-notation 

 ```
 fn MyFuction(int i = 0, int u = 0) {
  return self->i;
  return self->u;
 };

fn MyOtherFunction() {
 MyFunction()->i; 
 MyFunction()->u;
}
```
-----

### Negate 
Negate operator (!) has one purpose and that is to negate a Boolean value 

``` 
int p = 10; 
int i = 15;

if !(i > p) {} // normally this would be true, but here it's asking if it's NOT that so = false
```

Your order also matters:
- outside (`if !(i > p) {}`) means 'negate the whole condition'
- inside (`if (!i > p) {}`) means 'negate i'

-----

### increment 

Increment operator (++) adds 1 to a value 

```
for(int i = 0; i < 10; i++) {} // as this loop runs, i gets 1 added to it per iteration
```

outside of a for loop:

```
// Post-Increment
int x = 5; 

int a = x++; // x becomes 6 and a gets a 5

// Pre-Increment
int y = 5;
int b = ++y; // b gets 6 and y becomes 6
```

-----

### decrement 

Decrement operator (--) subtracts 1 from a value 

```
for(int i = 0; i < 10; i--) {} // as this loop runs, i gets 1 gets subtracted to it per iteration
```

outside of a for loop:

```
// Post-Decrement
int x = 5; 

int a = x--; // x becomes 4 and a gets a 5

// Pre-Decrement
int y = 5;
int b = --y; // b gets 4 and x becomes 4
```

-----

### self 

Self keyword (self) has one purpose and that is self always points to the immediate construct you are currently inside.

``` 
fn myFuction(int x = 10) {
 self->x; // self is the function (myFuction)
  fn MyFunction(int u = 10) {
   self->u; // self is the function (MyFunction)
   return self->u; // MyFunction
  }
  return self->x; // myFuction
}
```

- self **CANNOT** be chained together
------

### base
Base keyword (base) has one purpose, and that is base always points to the base construct you are currently inside of.

```
class myclass {
int MYINT;
float MYFLOAT;
fn myfunction() {
 int myfavint = base->MYINT; // points to myclass
 float myfavfloat = base->MYFLOAT; // points to myclass
 fn myotherfunction() {
 int continue = base->myfavint // points to myfunction
  struct mystruct {
   base->continue; // points to myotherfunction
  };
 };
};
};
```
- base **CANNOT** be chained together
------

### return
Return Keyword (return) has 3 purposes: 
- make function parameters and function variables public (exposed)
- end a program with a success or failure
- share return value back into function signature

#### make func params public
```
fn myFunction(int u = 10) {
 return {u}; // or return u;
};

fn MyOtherFunction() {
 myFunction()->u;
};
```

#### end a program with success or failure
**success**
```
fn main(args[]) {
 // do something
 return 0;
};
```
**failure**
```
fn main(args[]) {
 // do something
 return -1;
};
```

#### share return value back into the function signature 
```
int to_recieve; 

to_recieve = fn MyFunction() {}>.return; // functions return value gets shared back into the function signature and then that is shared into that integer
```
The same also applies to for loops

```
int to_Recieve;

to_Recieve = for(int i = 1; i <= 100; i++) {}>.return; // the for loops return value gets shared back into it's signature and then it shared into that integer
```
-------
