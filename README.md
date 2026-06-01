# 🎯 OOP Code Output Prediction Master Sheet

> **The MISSING skill for OOP exam questions: predicting code output across C++, Java, Python.**
> Constructor order, virtual functions, inheritance traces, overloading vs overriding outputs.
> 150 problems with step-by-step traces.

---

## 📑 Coverage

✅ **Constructor/destructor order** in inheritance
✅ **Virtual function dispatch** outputs
✅ **Method overriding** trace
✅ **Method overloading** resolution
✅ **Access modifier** errors
✅ **Diamond problem** outputs
✅ **Static vs instance** confusion
✅ **`this` / `self` / `super`** usage
✅ **Abstract class** instantiation errors
✅ **Operator overloading** results
✅ **Polymorphism** runtime behavior
✅ **NULL / segfault / undefined** cases

---

# 📚 SECTION A: CONSTRUCTOR / DESTRUCTOR ORDER (Q1-25)

---

**Q1.** What's the output?
```cpp
class A {
public:
    A() { cout << "A "; }
};
class B : public A {
public:
    B() { cout << "B "; }
};

int main() {
    B obj;
}
```
(A) A B  (B) B A  (C) B  (D) A
**Trace:** Base constructor runs first.
**Ans: A**

---

**Q2.** Output?
```cpp
class A { public: A() { cout << "A "; } ~A() { cout << "~A "; } };
class B : public A { public: B() { cout << "B "; } ~B() { cout << "~B "; } };

int main() {
    B obj;
}
```
(A) A B ~A ~B  (B) A B ~B ~A  (C) B A ~A ~B  (D) A B B A
**Trace:** Constructor: A then B. Destructor: REVERSE → ~B then ~A.
**Ans: B**

---

**Q3.** Java output?
```java
class A {
    A() { System.out.println("A"); }
}
class B extends A {
    B() { System.out.println("B"); }
}
public class Main {
    public static void main(String[] args) {
        new B();
    }
}
```
(A) A then B  (B) B then A  (C) Only B  (D) Only A
**Trace:** `super()` implicitly called first.
**Ans: A**

---

**Q4.** Python output?
```python
class A:
    def __init__(self):
        print("A")

class B(A):
    def __init__(self):
        print("B")

B()
```
(A) A then B  (B) B then A  (C) Only B  (D) Only A
**Trace:** Python does NOT auto-call parent `__init__`!
**Ans: C** — Only B prints

---

**Q5.** Python with super:
```python
class A:
    def __init__(self):
        print("A")

class B(A):
    def __init__(self):
        super().__init__()
        print("B")

B()
```
(A) A B  (B) B A  (C) B  (D) A
**Ans: A** — super() calls parent first

---

**Q6.** Multilevel inheritance:
```cpp
class A { public: A() { cout << "A "; } };
class B : public A { public: B() { cout << "B "; } };
class C : public B { public: C() { cout << "C "; } };

C obj;
```
(A) A B C  (B) C B A  (C) A C B  (D) A B
**Trace:** Top-down: A → B → C.
**Ans: A**

---

**Q7.** Multiple inheritance:
```cpp
class A { public: A() { cout << "A "; } };
class B { public: B() { cout << "B "; } };
class C : public A, public B {
public:
    C() { cout << "C "; }
};

C obj;
```
(A) A B C  (B) B A C  (C) C A B  (D) A C B
**Trace:** Order based on inheritance list — A, B, then C.
**Ans: A**

---

**Q8.** Same as Q7 but reversed list:
```cpp
class C : public B, public A {   // B first now!
    C() { cout << "C "; }
};
C obj;
```
(A) A B C  (B) B A C  (C) C B A  (D) A C B
**Trace:** Order by inheritance list (B first).
**Ans: B**

---

**Q9.** Output?
```cpp
class Base {
public:
    Base(int x) { cout << "Base(" << x << ") "; }
};
class Derived : public Base {
public:
    Derived() : Base(10) { cout << "Derived "; }
};

Derived d;
```
(A) Base(10) Derived  (B) Derived Base(10)  (C) Derived  (D) Compile error
**Ans: A**

---

**Q10.** Missing base constructor:
```cpp
class Base {
public:
    Base(int x) { ... }   // Only parameterized, NO default!
};
class Derived : public Base {
public:
    Derived() { ... }     // Missing : Base(...)
};

Derived d;
```
(A) Works  (B) Compile error  (C) Runtime error  (D) Calls default Base()

**Trace:** Derived's constructor doesn't explicitly call Base's constructor. Compiler tries Base() which doesn't exist → ERROR.
**Ans: B**

---

**Q11.** Java with super(args):
```java
class A {
    A(int x) { System.out.println("A " + x); }
}
class B extends A {
    B() {
        super(5);    // Calls A(5)
        System.out.println("B");
    }
}

new B();
```
(A) A 5 B  (B) B A 5  (C) B  (D) A B
**Ans: A**

---

**Q12.** Java implicit super:
```java
class A {
    A(int x) { ... }    // Only parameterized
}
class B extends A {
    B() {               // Implicit super() — but A() doesn't exist!
        System.out.println("B");
    }
}
```
What happens?
(A) Compiles  (B) Compile error  (C) Runtime error  (D) Calls A(0)
**Ans: B** — Same issue as C++

---

**Q13.** Python parent's __init__ NOT called:
```python
class A:
    def __init__(self):
        self.x = 5

class B(A):
    def __init__(self):
        pass    # No super call!

b = B()
print(b.x)
```
(A) 5  (B) None  (C) 0  (D) AttributeError
**Trace:** b.x never set because parent __init__ not called.
**Ans: D**

---

**Q14.** Static vs instance constructor:
```cpp
class A {
public:
    static int count;
    A() { count++; cout << count << " "; }
};
int A::count = 0;

int main() {
    A a1, a2, a3;
}
```
(A) 1 2 3  (B) 0 0 0  (C) 3 3 3  (D) 0 1 2
**Ans: A** — static counter increments

---

**Q15.** Object array creation:
```cpp
class A {
public:
    A() { cout << "A "; }
};

A arr[3];
```
(A) A  (B) A A  (C) A A A  (D) Nothing
**Ans: C** — Constructor called for each element

---

**Q16.** Object with constructor on heap:
```cpp
class A {
public:
    A() { cout << "A "; }
    ~A() { cout << "~A "; }
};

int main() {
    A* p = new A();
    // Forgot delete!
}
```
(A) A  (B) A ~A  (C) ~A A  (D) Nothing
**Trace:** No `delete` → destructor NOT called!
**Ans: A** — Memory leak, only A prints

---

**Q17.** With delete:
```cpp
A* p = new A();
delete p;
```
(A) A  (B) A ~A  (C) ~A  (D) Nothing
**Ans: B** — delete triggers destructor

---

**Q18.** Constructor in virtual inheritance:
```cpp
class A { public: A() { cout << "A "; } };
class B : virtual public A { public: B() { cout << "B "; } };
class C : virtual public A { public: C() { cout << "C "; } };
class D : public B, public C { public: D() { cout << "D "; } };

D obj;
```
(A) A B C D  (B) A B A C D  (C) B C A D  (D) A C B D
**Trace:** Virtual inheritance: A constructed only ONCE first. Then B, C, D.
**Ans: A**

---

**Q19.** Copy constructor:
```cpp
class A {
public:
    A() { cout << "A "; }
    A(const A& other) { cout << "Copy "; }
};

A a1;
A a2 = a1;    // Copy constructor!
A a3(a1);     // Also copy constructor
```
(A) A A A  (B) A Copy Copy  (C) A A Copy  (D) Copy A A
**Ans: B**

---

**Q20.** Constructor with default args:
```cpp
class A {
public:
    A(int x = 5) { cout << x << " "; }
};

A a;
A b(10);
```
(A) 5 10  (B) 5 5  (C) 10 10  (D) Error
**Ans: A**

---

**Q21.** Java's hidden default constructor:
```java
class A { }   // No constructor written

new A();      // Works?
```
(A) Compile error  (B) Works (compiler provides default)  (C) Runtime error  (D) Returns null
**Ans: B**

---

**Q22.** Java explicit constructor blocks default:
```java
class A {
    A(int x) { }
}

new A();   // ???
```
(A) Compile error  (B) Works  (C) Calls A(0)  (D) Runtime error
**Ans: A** — Default constructor not provided when explicit one exists

---

**Q23.** Python class without __init__:
```python
class A:
    pass

a = A()
print("OK")
```
(A) OK  (B) Error  (C) None  (D) Empty
**Ans: A** — Default __init__ inherited from object

---

**Q24.** Destructor order in multiple inheritance:
```cpp
class A { public: ~A() { cout << "~A "; } };
class B { public: ~B() { cout << "~B "; } };
class C : public A, public B { public: ~C() { cout << "~C "; } };

{
    C obj;
}   // obj destroyed
```
(A) ~A ~B ~C  (B) ~C ~B ~A  (C) ~C ~A ~B  (D) ~A ~C ~B
**Trace:** ~C first, then reverse of construction order: ~B, then ~A.
**Ans: B**

---

**Q25.** Constructor exception (C++):
```cpp
class A {
public:
    A() { cout << "A "; }
    ~A() { cout << "~A "; }
};

class B : public A {
public:
    B() { cout << "B "; throw runtime_error("err"); }
    ~B() { cout << "~B "; }
};

try { B obj; } catch(...) { }
```
(A) A B  (B) A B ~A  (C) A B ~B ~A  (D) A B ~A
**Trace:** A constructed (A), then B starts (B), then B throws. Since B's body wasn't completed, ~B is NOT called. But ~A IS called.
**Ans: B**

---

# 📚 SECTION B: METHOD OVERRIDING & VIRTUAL FUNCTIONS (Q26-50)

---

**Q26.** C++ without virtual:
```cpp
class A {
public:
    void show() { cout << "A"; }
};
class B : public A {
public:
    void show() { cout << "B"; }
};

A* p = new B();
p->show();
```
(A) A  (B) B  (C) Compile error  (D) AB
**Trace:** No virtual = static binding. Pointer type (A*) determines call.
**Ans: A**

---

**Q27.** C++ WITH virtual:
```cpp
class A {
public:
    virtual void show() { cout << "A"; }
};
class B : public A {
public:
    void show() override { cout << "B"; }
};

A* p = new B();
p->show();
```
(A) A  (B) B  (C) Compile error  (D) AB
**Trace:** Virtual = dynamic binding. Object type (B) determines call.
**Ans: B**

---

**Q28.** Java default is virtual:
```java
class A {
    void show() { System.out.println("A"); }
}
class B extends A {
    void show() { System.out.println("B"); }
}

A p = new B();
p.show();
```
(A) A  (B) B  (C) Compile error  (D) Random
**Ans: B** — All non-static methods virtual by default

---

**Q29.** Python automatic polymorphism:
```python
class A:
    def show(self): print("A")

class B(A):
    def show(self): print("B")

p = B()
p.show()
```
(A) A  (B) B  (C) Error  (D) Both
**Ans: B**

---

**Q30.** Static method "overriding" in Java:
```java
class A {
    static void show() { System.out.println("A"); }
}
class B extends A {
    static void show() { System.out.println("B"); }
}

A p = new B();
p.show();
```
(A) A  (B) B  (C) Compile error  (D) AB
**Trace:** Static methods are HIDDEN not overridden. Reference type matters.
**Ans: A**

---

**Q31.** Pure virtual:
```cpp
class A {
public:
    virtual void show() = 0;
};

A a;   // ???
```
(A) Works  (B) Compile error (cannot instantiate abstract)  (C) Runtime error  (D) Creates partial object
**Ans: B**

---

**Q32.** Abstract class with derived:
```cpp
class A {
public:
    virtual void show() = 0;
};
class B : public A {
public:
    void show() override { cout << "B"; }
};

B b;
b.show();
```
(A) Compile error  (B) B  (C) Runtime error  (D) Empty
**Ans: B**

---

**Q33.** Abstract Java:
```java
abstract class A {
    abstract void show();
}

A a = new A();   // ???
```
(A) Works  (B) Compile error  (C) null  (D) Runtime error
**Ans: B**

---

**Q34.** Abstract method not implemented:
```java
abstract class A {
    abstract void show();
}
class B extends A {
    // show() not overridden!
}

B b = new B();   // ???
```
(A) Works  (B) Compile error — B must also be abstract  (C) Runtime error  (D) Calls A.show()
**Ans: B**

---

**Q35.** Method overloading (C++):
```cpp
class A {
public:
    void show(int x) { cout << "int "; }
    void show(double x) { cout << "double "; }
};

A a;
a.show(5);
a.show(5.5);
```
(A) int int  (B) double double  (C) int double  (D) Ambiguous
**Ans: C**

---

**Q36.** Tricky overloading:
```cpp
class A {
public:
    void show(int x) { cout << "int "; }
    void show(int x, int y) { cout << "two "; }
};

A a;
a.show(5);
a.show(5, 10);
```
(A) int int  (B) int two  (C) two int  (D) Ambiguous
**Ans: B**

---

**Q37.** Overloading by return type only:
```cpp
class A {
public:
    int show() { return 1; }
    double show() { return 2.0; }   // Same params!
};
```
(A) Works  (B) Compile error — cannot overload by return type alone  (C) Runtime  (D) Warning only
**Ans: B**

---

**Q38.** Java overloading:
```java
class A {
    void show(int x) { System.out.println("int"); }
    void show(long x) { System.out.println("long"); }
}

new A().show(5);    // Which is called?
```
(A) int  (B) long  (C) Ambiguous  (D) Error
**Trace:** 5 is int by default → int version.
**Ans: A**

---

**Q39.** Method hiding in Java (private):
```java
class A {
    private void show() { System.out.println("A"); }
}
class B extends A {
    void show() { System.out.println("B"); }   // NOT override!
}

A p = new B();
// p.show();   // private, can't call from outside
```
B's show() is:
(A) Override of A's  (B) NOT an override (private not inherited)  (C) Compile error  (D) Same as A's
**Ans: B** — Private methods are not inherited or overridable

---

**Q40.** Virtual destructor importance:
```cpp
class A {
public:
    ~A() { cout << "~A "; }   // NOT virtual!
};
class B : public A {
public:
    ~B() { cout << "~B "; }
};

A* p = new B();
delete p;
```
(A) ~A ~B  (B) ~B ~A  (C) ~A only  (D) Memory leak

**Trace:** Without virtual destructor, only A's destructor called → B's resources leaked!
**Ans: C**

---

**Q41.** With virtual destructor:
```cpp
class A {
public:
    virtual ~A() { cout << "~A "; }
};
class B : public A {
public:
    ~B() { cout << "~B "; }
};

A* p = new B();
delete p;
```
(A) ~A ~B  (B) ~B ~A  (C) ~A only  (D) ~B only
**Trace:** Virtual → derived destructor called first, then base.
**Ans: B**

---

**Q42.** Calling overridden method via base:
```cpp
class A {
public:
    virtual void show() { cout << "A "; }
};
class B : public A {
public:
    void show() override {
        A::show();         // Call base version
        cout << "B ";
    }
};

B b;
b.show();
```
(A) A B  (B) B A  (C) B  (D) A
**Ans: A**

---

**Q43.** Java super.method():
```java
class A {
    void show() { System.out.println("A"); }
}
class B extends A {
    void show() {
        super.show();
        System.out.println("B");
    }
}

new B().show();
```
(A) A B  (B) B A  (C) B  (D) A
**Ans: A**

---

**Q44.** Operator overloading C++:
```cpp
class Point {
public:
    int x, y;
    Point(int a, int b) : x(a), y(b) {}
    Point operator+(const Point& p) {
        return Point(x + p.x, y + p.y);
    }
};

Point p1(1, 2), p2(3, 4);
Point p3 = p1 + p2;
cout << p3.x << " " << p3.y;
```
(A) 1 2  (B) 3 4  (C) 4 6  (D) Error
**Ans: C**

---

**Q45.** Python operator overloading:
```python
class Point:
    def __init__(self, x, y):
        self.x = x; self.y = y
    def __add__(self, other):
        return Point(self.x + other.x, self.y + other.y)

p = Point(1, 2) + Point(3, 4)
print(p.x, p.y)
```
(A) 1 2  (B) 3 4  (C) 4 6  (D) Error
**Ans: C**

---

**Q46.** Operator overloading - precedence:
```cpp
class A {
public:
    A operator+(int x) { cout << "+ "; return *this; }
    A operator*(int x) { cout << "* "; return *this; }
};

A a;
a + 5 * 3;
```
Output:
(A) + *  (B) * +  (C) +  (D) *
**Trace:** Normal precedence: 5*3=15 evaluated first (built-in *), then a + 15.
**Ans: C** — Only + prints since 5*3 uses built-in *

---

**Q47.** Pure virtual called from constructor:
```cpp
class A {
public:
    A() { show(); }    // Calls virtual!
    virtual void show() { cout << "A "; }
};
class B : public A {
public:
    void show() override { cout << "B "; }
};

B b;
```
(A) A  (B) B  (C) A B  (D) Undefined
**Trace:** **CRITICAL!** During constructor, virtual dispatch uses CURRENT class's version, NOT derived. A's show() called.
**Ans: A**

---

**Q48.** Object slicing:
```cpp
class A {
public:
    virtual void show() { cout << "A "; }
};
class B : public A {
public:
    void show() override { cout << "B "; }
};

B b;
A a = b;   // OBJECT SLICING!
a.show();
```
(A) A  (B) B  (C) Compile error  (D) Undefined
**Trace:** B's extra parts sliced off. `a` is pure A now.
**Ans: A**

---

**Q49.** Reference no slicing:
```cpp
B b;
A& a = b;     // No slicing - reference
a.show();
```
(A) A  (B) B  (C) Error  (D) Both
**Ans: B**

---

**Q50.** Java instanceof:
```java
class A { }
class B extends A { }

A obj = new B();
System.out.println(obj instanceof A);
System.out.println(obj instanceof B);
```
(A) true true  (B) true false  (C) false true  (D) false false
**Trace:** Object is B which IS-A A.
**Ans: A**

---

# 📚 SECTION C: INHERITANCE TRACE (Q51-80)

---

**Q51.** Diamond problem output:
```cpp
class A { public: int x; A() { x = 1; } };
class B : public A { };
class C : public A { };
class D : public B, public C { };

D d;
// d.x = 5;   // Ambiguous!
d.B::x = 5;
d.C::x = 10;
cout << d.B::x << " " << d.C::x;
```
(A) 5 10  (B) 10 10  (C) Compile error on access  (D) 5 5
**Trace:** Without virtual, D has 2 copies of x (one from B's A, one from C's A).
**Ans: A**

---

**Q52.** Virtual inheritance fixes diamond:
```cpp
class A { public: int x; A() { x = 1; } };
class B : virtual public A { };
class C : virtual public A { };
class D : public B, public C { };

D d;
d.x = 5;       // No ambiguity!
cout << d.x;
```
(A) 5  (B) 1  (C) Ambiguous  (D) Compile error
**Ans: A** — Only ONE copy of A

---

**Q53.** Access modifier inheritance (private inheritance):
```cpp
class A {
public:
    int x;
protected:
    int y;
};
class B : private A {
    // A's public x → B's private x
    // A's protected y → B's private y
};

B b;
// b.x = 5;   // ???
```
(A) Works  (B) Compile error — x is private in B  (C) Runtime error  (D) Garbage
**Ans: B**

---

**Q54.** Multiple inheritance accessing members:
```cpp
class A {
public:
    void show() { cout << "A "; }
};
class B {
public:
    void show() { cout << "B "; }
};
class C : public A, public B { };

C c;
// c.show();   // Ambiguous!
c.A::show();
c.B::show();
```
(A) A B  (B) AB  (C) Ambiguous  (D) Compile error
**Ans: A** — Scoped resolution fixes ambiguity

---

**Q55.** Java doesn't have private inheritance:
```java
class A { protected int x = 5; }
class B extends A { void show() { System.out.println(x); } }

new B().show();
```
(A) 5  (B) Error  (C) 0  (D) null
**Ans: A** — protected accessible in subclass

---

**Q56.** Python MRO:
```python
class A:
    def show(self): print("A")
class B(A):
    def show(self): print("B")
class C(A):
    def show(self): print("C")
class D(B, C):
    pass

D().show()
```
(A) A  (B) B  (C) C  (D) D
**Trace:** MRO: D → B → C → A. B has show, prints B.
**Ans: B**

---

**Q57.** Python MRO order:
```python
class A: pass
class B(A): pass
class C(A): pass
class D(B, C): pass

print(D.__mro__)
```
(A) D B C A object  (B) D C B A object  (C) D A B C object  (D) D B A C object
**Ans: A** — C3 linearization

---

**Q58.** super() with multiple inheritance Python:
```python
class A:
    def __init__(self): print("A")
class B(A):
    def __init__(self):
        super().__init__()
        print("B")
class C(A):
    def __init__(self):
        super().__init__()
        print("C")
class D(B, C):
    def __init__(self):
        super().__init__()
        print("D")

D()
```
(A) A B C D  (B) D C B A  (C) A C B D  (D) D B C A
**Trace:** MRO D→B→C→A. super in D calls B. super in B calls C (next in MRO!). super in C calls A. Reverse on returns.
**Ans: C**

---

**Q59.** Java interface multiple inheritance:
```java
interface A { default void show() { System.out.println("A"); } }
interface B { default void show() { System.out.println("B"); } }
class C implements A, B {
    // Must override show() to resolve!
}
```
What happens?
(A) Works  (B) Compile error — diamond ambiguity for defaults  (C) Calls A  (D) Calls B
**Ans: B**

---

**Q60.** Java interface inheritance resolution:
```java
interface A { default void show() { System.out.println("A"); } }
interface B { default void show() { System.out.println("B"); } }
class C implements A, B {
    @Override
    public void show() {
        A.super.show();
        B.super.show();
    }
}

new C().show();
```
(A) A B  (B) B A  (C) C  (D) Error
**Ans: A**

---

**Q61.** Inheritance with static method:
```java
class A {
    static int x = 5;
}
class B extends A {
    static int x = 10;
}

System.out.println(A.x + " " + B.x);
```
(A) 5 10  (B) 10 10  (C) 5 5  (D) Error
**Ans: A** — Static fields hidden, not overridden

---

**Q62.** super() chain in Python:
```python
class A:
    def __init__(self): self.x = 1
class B(A):
    def __init__(self):
        super().__init__()
        self.y = 2
class C(B):
    def __init__(self):
        super().__init__()
        self.z = 3

c = C()
print(c.x, c.y, c.z)
```
(A) 1 2 3  (B) 3 2 1  (C) 1 0 3  (D) AttributeError
**Ans: A**

---

**Q63.** Inherited but private:
```java
class A {
    private int x = 5;
    public int getX() { return x; }
}
class B extends A {
    public int show() { return x; }   // ???
}
```
(A) Works  (B) Compile error  (C) Returns 0  (D) Returns 5
**Trace:** Private field not directly accessible in subclass.
**Ans: B**

---

**Q64.** Through getter:
```java
class B extends A {
    public int show() { return getX(); }   // OK
}

new B().show();   // ???
```
(A) 0  (B) 5  (C) Error  (D) null
**Ans: B**

---

**Q65.** Multilevel destructor order:
```cpp
class A { public: ~A() { cout << "A "; } };
class B : public A { public: ~B() { cout << "B "; } };
class C : public B { public: ~C() { cout << "C "; } };

{ C obj; }
```
(A) A B C  (B) C B A  (C) C A B  (D) A C B
**Ans: B**

---

**Q66.** Inheritance with friend:
```cpp
class A {
    friend class B;
    int x = 5;
};
class B {
public:
    void show(A& a) { cout << a.x; }
};

class C : public B {
public:
    void show2(A& a) { cout << a.x; }   // ???
};
```
(A) Works  (B) Compile error — friendship not inherited  (C) Runtime error  (D) 5
**Ans: B** — Friendship is NOT inherited

---

**Q67.** Constructor chain failure:
```cpp
class A {
public:
    A(int x) { ... }
};
class B : public A {
public:
    B() : A(5) { cout << "B"; }
};

B b;
```
(A) B  (B) Compile error  (C) A then B  (D) Runtime error
**Ans: A** — A's body has nothing to print, only B prints

---

**Q68.** Inheriting interface and class (Java):
```java
interface Walker { void walk(); }
class Animal { void breathe() { ... } }
class Dog extends Animal implements Walker {
    public void walk() { System.out.println("walking"); }
}
```
What's the order?
(A) `extends` must come before `implements`  (B) `implements` before `extends`  (C) Either  (D) Error
**Ans: A** — Java syntax requires extends first

---

**Q69.** Protected vs public inheritance C++:
```cpp
class A { public: int x = 5; };
class B : protected A { };

B b;
// b.x;   // ???
```
(A) 5  (B) Compile error  (C) 0  (D) Garbage
**Trace:** Protected inheritance makes x protected → not accessible externally.
**Ans: B**

---

**Q70.** Class without virtual destructor — undefined behavior:
```cpp
class A {
public:
    virtual void show() { }
    // No virtual destructor!
};
class B : public A {
    int* data;
public:
    B() { data = new int[100]; }
    ~B() { delete[] data; }
};

A* p = new B();
delete p;   // Calls A's destructor only!
```
What happens?
(A) Works  (B) Memory leak (B's destructor not called)  (C) Crash  (D) Undefined
**Ans: B** — `data` array never freed

---

**Q71.** Initialization list order:
```cpp
class A {
    int x, y;
public:
    A() : y(5), x(y) { }   // x initialized BEFORE y by declaration order!
};

A a;
cout << a.x << " " << a.y;
```
(A) 5 5  (B) Garbage 5  (C) 0 5  (D) Compile error
**Trace:** Initialization order = declaration order (x then y), NOT init list order!
**Ans: B** — x initialized with uninitialized y → garbage

---

**Q72.** Overriding non-virtual:
```cpp
class A {
public:
    void show() { cout << "A"; }   // NOT virtual
};
class B : public A {
public:
    void show() { cout << "B"; }   // "Hides" A's show
};

A* p = new B();
p->show();
B* q = new B();
q->show();
```
(A) A A  (B) B B  (C) A B  (D) B A
**Trace:** Both p and q point to B. But p is A*, so static binding via A's table.
**Ans: C**

---

**Q73.** Polymorphism via reference:
```cpp
class A {
public:
    virtual void show() { cout << "A"; }
};
class B : public A {
public:
    void show() override { cout << "B"; }
};

B b;
A& ref = b;
ref.show();
```
(A) A  (B) B  (C) Error  (D) Both
**Ans: B**

---

**Q74.** Array of base pointers:
```cpp
A* arr[3];
arr[0] = new A();
arr[1] = new B();
arr[2] = new B();
for(int i = 0; i < 3; i++) arr[i]->show();
```
(Same A,B with virtual)
(A) A A A  (B) A B B  (C) B B B  (D) A B A
**Ans: B**

---

**Q75.** Java covariant return:
```java
class Animal {
    Animal reproduce() { return new Animal(); }
}
class Dog extends Animal {
    @Override
    Dog reproduce() { return new Dog(); }   // Covariant!
}

Animal a = new Dog();
Animal child = a.reproduce();
System.out.println(child.getClass().getSimpleName());
```
(A) Animal  (B) Dog  (C) Object  (D) Error
**Ans: B**

---

**Q76.** Static initialization:
```cpp
class A {
public:
    static int counter;
    A() { counter++; }
};
int A::counter = 0;

A a, b, c;
cout << A::counter;
```
(A) 0  (B) 1  (C) 3  (D) Compile error
**Ans: C**

---

**Q77.** Static method without object:
```cpp
class A {
public:
    static void show() { cout << "Static"; }
};

A::show();    // No object needed!
```
(A) Static  (B) Compile error  (C) Runtime error  (D) Empty
**Ans: A**

---

**Q78.** Java equals vs ==:
```java
String a = new String("hello");
String b = new String("hello");
System.out.println(a == b);
System.out.println(a.equals(b));
```
(A) true true  (B) true false  (C) false true  (D) false false
**Trace:** `==` checks references (different objects). `equals` checks values.
**Ans: C**

---

**Q79.** Python equals:
```python
class A:
    def __init__(self, x): self.x = x

a = A(5)
b = A(5)
print(a == b)
```
(A) True  (B) False  (C) Error  (D) None
**Trace:** Default `==` compares identity (like Java `==`). Different objects → False.
**Ans: B**

---

**Q80.** With __eq__:
```python
class A:
    def __init__(self, x): self.x = x
    def __eq__(self, other): return self.x == other.x

a = A(5); b = A(5)
print(a == b)
```
(A) True  (B) False  (C) Error  (D) None
**Ans: A**

---

# 📚 SECTION D: STATIC, ACCESS, COMMON PITFALLS (Q81-110)

---

**Q81.** Access private from outside:
```cpp
class A {
private:
    int x = 5;
};

A a;
// cout << a.x;   // ???
```
(A) 5  (B) Compile error  (C) 0  (D) Garbage
**Ans: B**

---

**Q82.** Friend access:
```cpp
class A {
private:
    int x = 5;
    friend void show(A& a);
};
void show(A& a) { cout << a.x; }

A a;
show(a);
```
(A) 5  (B) Compile error  (C) 0  (D) Garbage
**Ans: A**

---

**Q83.** Static method accessing instance:
```cpp
class A {
    int x;
public:
    static void show() { cout << x; }   // ???
};
```
(A) Works  (B) Compile error — static can't access instance  (C) Prints 0  (D) Garbage
**Ans: B**

---

**Q84.** Java static accessing this:
```java
class A {
    int x;
    static void show() {
        System.out.println(this.x);   // ???
    }
}
```
(A) Works  (B) Compile error  (C) Prints 0  (D) null
**Ans: B**

---

**Q85.** Python class method:
```python
class A:
    x = 0
    @classmethod
    def increment(cls):
        cls.x += 1

A.increment()
A.increment()
print(A.x)
```
(A) 0  (B) 1  (C) 2  (D) Error
**Ans: C**

---

**Q86.** Python class vs instance variable:
```python
class A:
    count = 0    # Class variable

a = A()
b = A()
a.count = 5    # Creates INSTANCE variable!
print(a.count, b.count, A.count)
```
(A) 5 5 5  (B) 5 0 0  (C) 0 0 0  (D) Error
**Trace:** a.count creates instance var that shadows class var.
**Ans: B**

---

**Q87.** Python list as default arg:
```python
class A:
    def __init__(self, items=[]):
        self.items = items
    def add(self, x):
        self.items.append(x)

a = A()
a.add(1)
b = A()
print(b.items)
```
(A) []  (B) [1]  (C) Error  (D) [None]
**Trace:** CLASSIC BUG! Default list shared across instances.
**Ans: B**

---

**Q88.** Mutable class attribute:
```python
class A:
    items = []    # Shared!

a = A()
a.items.append(1)
b = A()
print(b.items)
```
(A) []  (B) [1]  (C) Error  (D) None
**Ans: B** — Same shared list

---

**Q89.** Java final variable:
```java
class A {
    final int x = 5;
}

A a = new A();
// a.x = 10;   // ???
```
(A) Works  (B) Compile error  (C) Runtime error  (D) Warning
**Ans: B**

---

**Q90.** Final class:
```java
final class A { }
class B extends A { }   // ???
```
(A) Works  (B) Compile error  (C) Runtime error  (D) B has no methods
**Ans: B**

---

**Q91.** Abstract class instantiation:
```java
abstract class A {
    abstract void show();
}

A a = new A();   // ???
```
(A) Works  (B) Compile error  (C) Runtime error  (D) Anonymous OK
**Ans: B**

---

**Q92.** Anonymous abstract:
```java
abstract class A {
    abstract void show();
}

A a = new A() {
    @Override
    void show() { System.out.println("OK"); }
};
a.show();
```
(A) OK  (B) Compile error  (C) Runtime  (D) null
**Ans: A**

---

**Q93.** Interface multiple inheritance:
```java
interface I1 { void f(); }
interface I2 { void g(); }
class A implements I1, I2 {
    public void f() { System.out.print("f "); }
    public void g() { System.out.print("g "); }
}

new A().f();
new A().g();
```
(A) f g  (B) g f  (C) f  (D) Error
**Ans: A**

---

**Q94.** Constructor without return:
```cpp
class A {
public:
    void A() { }    // BUG! has return type 'void'
};
```
What is this?
(A) Constructor  (B) Method named A  (C) Compile error  (D) Both A and method
**Trace:** With `void`, it's NOT a constructor — just a method. Original constructor (default) still exists.
**Ans: B**

---

**Q95.** Method hiding warning:
```java
class A {
    static void show() { System.out.println("A"); }
}
class B extends A {
    static void show() { System.out.println("B"); }
}

A a = new B();
a.show();
```
(A) A  (B) B  (C) Error  (D) Both
**Trace:** Static = no polymorphism. Reference type wins.
**Ans: A**

---

**Q96.** Instance method override (Java):
```java
class A {
    void show() { System.out.println("A"); }
}
class B extends A {
    void show() { System.out.println("B"); }
}

A a = new B();
a.show();
```
(A) A  (B) B  (C) Error  (D) Both
**Ans: B**

---

**Q97.** Java casting downcast:
```java
class A { }
class B extends A { void special() { System.out.println("B"); } }

A a = new B();
((B)a).special();
```
(A) B  (B) ClassCastException  (C) Compile error  (D) null
**Ans: A** — Valid downcast

---

**Q98.** Invalid downcast:
```java
A a = new A();
((B)a).special();
```
(A) B  (B) ClassCastException  (C) Compile error  (D) null
**Ans: B**

---

**Q99.** Python isinstance:
```python
class A: pass
class B(A): pass

b = B()
print(isinstance(b, A))
print(isinstance(b, B))
print(isinstance(A(), B))
```
(A) True True True  (B) True True False  (C) False True False  (D) True False False
**Ans: B**

---

**Q100.** Python type():
```python
class A: pass
class B(A): pass

b = B()
print(type(b) == A)
print(type(b) == B)
```
(A) True True  (B) True False  (C) False True  (D) False False
**Trace:** type() is strict (no inheritance check).
**Ans: C**

---

**Q101.** Class method vs static method:
```python
class A:
    @classmethod
    def method1(cls): print("class", cls.__name__)
    @staticmethod
    def method2(): print("static")

A.method1()
A.method2()
```
(A) class A static  (B) static class A  (C) Error  (D) class static
**Ans: A**

---

**Q102.** Self vs cls:
```python
class A:
    @classmethod
    def show(cls):
        cls.count = 5

A.show()
print(A.count)
```
(A) 5  (B) 0  (C) AttributeError  (D) None
**Ans: A**

---

**Q103.** Python property:
```python
class A:
    def __init__(self):
        self._x = 5
    @property
    def x(self): return self._x

a = A()
print(a.x)        # No parentheses!
# a.x = 10        # Read-only!
```
(A) 5  (B) Method object  (C) Error  (D) 0
**Ans: A**

---

**Q104.** Setting read-only property:
```python
a = A()
a.x = 10   # No setter defined!
```
(A) Works  (B) AttributeError  (C) Silent failure  (D) Modifies _x
**Ans: B**

---

**Q105.** Java getClass:
```java
class A { }
class B extends A { }

A obj = new B();
System.out.println(obj.getClass().getSimpleName());
```
(A) A  (B) B  (C) Object  (D) Error
**Trace:** getClass() returns actual class.
**Ans: B**

---

**Q106.** C++ typeid:
```cpp
#include <typeinfo>
class A { virtual void show() {} };
class B : public A { };

A* p = new B();
cout << typeid(*p).name();
```
(A) A  (B) B  (C) implementation-defined  (D) Garbage
**Trace:** With virtual function, RTTI gives actual type.
**Ans: B** (or C — names are implementation-defined but reflect B)

---

**Q107.** dynamic_cast:
```cpp
class A { virtual void show() {} };
class B : public A { };

A* p = new B();
B* q = dynamic_cast<B*>(p);
cout << (q ? "OK" : "FAIL");
```
(A) OK  (B) FAIL  (C) Error  (D) null
**Ans: A**

---

**Q108.** Invalid dynamic_cast:
```cpp
A* p = new A();
B* q = dynamic_cast<B*>(p);
cout << (q ? "OK" : "FAIL");
```
(A) OK  (B) FAIL  (C) Crash  (D) Throws
**Trace:** dynamic_cast returns nullptr on failure for pointers.
**Ans: B**

---

**Q109.** Java throws:
```java
class A {
    void show() throws Exception { }
}
class B extends A {
    void show() { }   // Can omit throws (override OK)
}
```
B's override is:
(A) Valid  (B) Compile error — must throw  (C) Runtime error  (D) Warning
**Ans: A** — Can throw FEWER exceptions

---

**Q110.** Java throws more:
```java
class A {
    void show() { }   // No throws
}
class B extends A {
    void show() throws IOException { }   // ???
}
```
(A) Valid  (B) Compile error — cannot throw more checked exceptions  (C) Warning  (D) Runtime
**Ans: B**

---

# 📚 SECTION E: TRICKY OOP OUTPUTS (Q111-150)

---

**Q111.** Self-referential string output:
```cpp
class A {
public:
    A() { cout << this; }    // Prints pointer address
};

A a;
```
(A) Address (e.g., 0x7fff...)  (B) 1  (C) 0  (D) "this"
**Ans: A**

---

**Q112.** Override + private:
```java
class A {
    public void show() { System.out.println("A"); }
}
class B extends A {
    private void show() { System.out.println("B"); }   // Less restrictive — ERROR
}
```
(A) Works  (B) Compile error — cannot reduce visibility  (C) Calls A  (D) Calls B
**Ans: B**

---

**Q113.** More restrictive override:
```java
class A {
    protected void show() { System.out.println("A"); }
}
class B extends A {
    public void show() { System.out.println("B"); }   // More accessible — OK!
}
```
(A) Works  (B) Compile error  (C) Calls A  (D) Both
**Ans: A** — Can INCREASE visibility, not decrease

---

**Q114.** Method overloading with auto-conversion:
```cpp
void show(int x) { cout << "int "; }
void show(double x) { cout << "double "; }

show(5);
show(5.5f);    // float
show('A');     // char
```
(A) int double int  (B) int int int  (C) int double double  (D) Error
**Trace:** 
- 5 = int → int
- 5.5f = float → upgrades to double
- 'A' = char → upgrades to int
**Ans: A**

---

**Q115.** Java integer autoboxing:
```java
Integer a = 100;
Integer b = 100;
Integer c = 200;
Integer d = 200;
System.out.println(a == b);
System.out.println(c == d);
```
(A) true true  (B) true false  (C) false true  (D) false false
**Trace:** Integer cache for -128 to 127. Same reference for 100, different for 200.
**Ans: B**

---

**Q116.** Java string pool:
```java
String a = "hello";
String b = "hello";
String c = new String("hello");
System.out.println(a == b);
System.out.println(a == c);
```
(A) true true  (B) true false  (C) false true  (D) false false
**Ans: B** — Pool same ref; new creates new object

---

**Q117.** Python is vs ==:
```python
a = [1, 2, 3]
b = [1, 2, 3]
print(a == b)
print(a is b)
```
(A) True True  (B) True False  (C) False True  (D) False False
**Trace:** Values equal but different objects.
**Ans: B**

---

**Q118.** Python small int cache:
```python
a = 5
b = 5
print(a is b)
```
(A) True  (B) False  (C) Implementation dependent  (D) Error
**Ans: A** — Small ints cached

---

**Q119.** Python None comparison:
```python
x = None
print(x == None)
print(x is None)
```
(A) True True  (B) True False  (C) False True  (D) False False
**Ans: A** — Both work, but `is` preferred

---

**Q120.** Diamond and shared state (virtual inheritance):
```cpp
class Base { public: int x; };
class Left : virtual public Base { };
class Right : virtual public Base { };
class Final : public Left, public Right { };

Final f;
f.x = 5;
((Left&)f).x = 10;
((Right&)f).x = 20;
cout << f.x;
```
(A) 5  (B) 10  (C) 20  (D) Garbage
**Trace:** Virtual inheritance = ONE shared base. All modify same x.
**Ans: C**

---

**Q121.** Without virtual inheritance:
```cpp
class Base { public: int x; };
class Left : public Base { };
class Right : public Base { };
class Final : public Left, public Right { };

Final f;
((Left&)f).x = 10;
((Right&)f).x = 20;
cout << ((Left&)f).x << " " << ((Right&)f).x;
```
(A) 10 20  (B) 20 20  (C) 10 10  (D) Error
**Trace:** Two copies of x → independent.
**Ans: A**

---

**Q122.** Java static block:
```java
class A {
    static int x;
    static {
        x = 10;
        System.out.println("Static block");
    }
}

System.out.println(A.x);
```
(A) 10  (B) Static block then 10  (C) Error  (D) 0
**Trace:** Static block runs once when class loaded.
**Ans: B**

---

**Q123.** Multiple static blocks:
```java
class A {
    static {
        System.out.print("A1 ");
    }
    static {
        System.out.print("A2 ");
    }
}

new A();
```
(A) A1  (B) A2  (C) A1 A2  (D) A2 A1
**Ans: C** — In order they appear

---

**Q124.** Java initializer order:
```java
class A {
    static int x = init("static");
    int y = init("instance");
    
    A() { System.out.println("constructor"); }
    
    static int init(String type) {
        System.out.println(type);
        return 0;
    }
}

System.out.println("=== creating ===");
new A();
new A();
```
What prints?
(A) static, =, instance, constructor, instance, constructor  (B) static, =, constructor, instance, ...  (C) All on first instance  (D) Random
**Trace:**
- static (class load)
- "=== creating ==="
- instance, constructor (first new)
- instance, constructor (second new)
**Ans: A**

---

**Q125.** Constructor with default arg vs overload:
```cpp
class A {
public:
    A() { cout << "default "; }
    A(int x = 5) { cout << "param " << x << " "; }
};

A a;
```
(A) default  (B) param 5  (C) Ambiguous  (D) Error
**Ans: C** — Compile error due to ambiguity

---

**Q126.** Java throws unchecked:
```java
class A {
    void show() throws RuntimeException { }
}
class B extends A {
    void show() { }   // No throws needed for RuntimeException
}
```
(A) Works  (B) Compile error  (C) Warning  (D) Error
**Ans: A** — Unchecked exceptions don't need declaration

---

**Q127.** Singleton bug:
```java
class Singleton {
    private static Singleton instance;
    private Singleton() { }
    public static Singleton getInstance() {
        if (instance == null)
            instance = new Singleton();
        return instance;
    }
}
```
What's the issue?
(A) None  (B) Not thread-safe  (C) Memory leak  (D) Compile error
**Ans: B**

---

**Q128.** Thread-safe singleton:
```java
public static synchronized Singleton getInstance() {
    ...
}
```
What does synchronized do?
(A) Nothing  (B) Locks access — only one thread at a time  (C) Slows down  (D) Both B and C
**Ans: D**

---

**Q129.** Java interface fields:
```java
interface I {
    int x = 5;    // Implicitly public static final
}
class A implements I {
    void show() {
        // x = 10;   // ???
        System.out.println(x);
    }
}
new A().show();
```
(A) 5  (B) 10  (C) Compile error (x is final)  (D) 0
**Trace:** Field IS public static final 5. Cannot reassign. show() prints 5.
**Ans: A**

---

**Q130.** Functional interface:
```java
@FunctionalInterface
interface F {
    void run();
    // void run2();   // ???
}
```
Adding run2() causes:
(A) Works  (B) Compile error — must have exactly one abstract method  (C) Warning  (D) Works at runtime
**Ans: B**

---

**Q131.** Java lambda:
```java
Runnable r = () -> System.out.println("Hello");
r.run();
```
(A) Hello  (B) Error  (C) Empty  (D) "()"
**Ans: A**

---

**Q132.** Python lambda:
```python
f = lambda x: x * 2
print(f(5))
```
(A) 5  (B) 10  (C) "5*2"  (D) Error
**Ans: B**

---

**Q133.** Inner class access:
```java
class Outer {
    int x = 10;
    class Inner {
        int show() { return x; }   // Can access outer
    }
}

Outer o = new Outer();
Outer.Inner i = o.new Inner();
System.out.println(i.show());
```
(A) 10  (B) 0  (C) Error  (D) null
**Ans: A**

---

**Q134.** Static nested:
```java
class Outer {
    int x = 10;
    static class Static {
        int show() { return x; }   // ???
    }
}
```
(A) Works  (B) Compile error — static can't access instance  (C) 0  (D) null
**Ans: B**

---

**Q135.** Python decorators:
```python
def deco(func):
    def wrapper():
        print("Before")
        func()
        print("After")
    return wrapper

@deco
def hello():
    print("Hello")

hello()
```
(A) Hello  (B) Before Hello After  (C) Before After  (D) Error
**Ans: B**

---

**Q136.** Decorator with args:
```python
def repeat(n):
    def deco(func):
        def wrapper():
            for _ in range(n): func()
        return wrapper
    return deco

@repeat(3)
def say_hi():
    print("hi")

say_hi()
```
(A) hi  (B) hi hi hi  (C) hi×n  (D) Error
**Ans: B** — Prints hi 3 times

---

**Q137.** Python multiple inheritance __init__:
```python
class A:
    def __init__(self): print("A")
class B:
    def __init__(self): print("B")
class C(A, B):
    def __init__(self):
        A.__init__(self)   # Explicit
        B.__init__(self)   # Explicit

C()
```
(A) A B  (B) B A  (C) A only  (D) Both calls A.__init__ twice via super
**Ans: A**

---

**Q138.** Abstract method body in C++:
```cpp
class A {
public:
    virtual void show() = 0;
};

void A::show() { cout << "A::show"; }   // CAN have implementation!

class B : public A {
public:
    void show() override { A::show(); cout << " B"; }
};

B b;
b.show();
```
(A) A::show B  (B) B  (C) Error  (D) Compile error
**Trace:** Pure virtual CAN have body (rare but legal).
**Ans: A**

---

**Q139.** Abstract method in Python without ABC:
```python
class A:
    def show(self):
        raise NotImplementedError("Implement me")

class B(A):
    pass

B().show()
```
(A) Works silently  (B) NotImplementedError raised  (C) AttributeError  (D) None
**Ans: B**

---

**Q140.** Method resolution complex:
```python
class A:
    def show(self): return "A"
class B(A):
    def show(self): return "B"
class C(A):
    def show(self): return "C"
class D(B, C):
    pass
class E(D):
    pass

print(E().show())
print(E.__mro__)
```
(A) B / (E, D, B, C, A, object)  (B) C / (E, D, C, B, A, object)  (C) A / ...  (D) D / ...
**Trace:** MRO: E → D → B → C → A → object. show() found in B.
**Ans: A**

---

**Q141.** Operator __radd__:
```python
class A:
    def __init__(self, x): self.x = x
    def __radd__(self, other): return other + self.x

result = 5 + A(10)   # int.__add__ fails, calls A.__radd__
print(result)
```
(A) 5  (B) 10  (C) 15  (D) Error
**Ans: C**

---

**Q142.** __str__ vs __repr__:
```python
class A:
    def __str__(self): return "str"
    def __repr__(self): return "repr"

a = A()
print(a)
print(repr(a))
print([a])
```
What prints?
(A) str repr [str]  (B) repr str [repr]  (C) str repr [repr]  (D) repr repr [str]
**Trace:** print uses __str__, repr() uses __repr__, list display uses __repr__.
**Ans: C**

---

**Q143.** __len__:
```python
class A:
    def __len__(self): return 5

a = A()
print(len(a))
if a: print("truthy")
else: print("falsy")
```
(A) 5 truthy  (B) 5 falsy  (C) Error  (D) Different
**Trace:** len = 5. bool(a) checks __bool__ then __len__. len > 0 → truthy.
**Ans: A**

---

**Q144.** Empty __len__:
```python
class A:
    def __len__(self): return 0

if A(): print("truthy")
else: print("falsy")
```
(A) truthy  (B) falsy  (C) Error  (D) Both
**Ans: B**

---

**Q145.** Java method reference:
```java
list.forEach(System.out::println);
```
Equivalent to:
(A) list.forEach(x -> System.out.println(x))  (B) list.forEach(println)  (C) Error  (D) Both same effect
**Ans: A** (and D)

---

**Q146.** Stream operations:
```java
List<Integer> nums = Arrays.asList(1, 2, 3, 4, 5);
int sum = nums.stream().mapToInt(Integer::intValue).sum();
System.out.println(sum);
```
(A) 15  (B) 0  (C) [1,2,3,4,5]  (D) Error
**Ans: A**

---

**Q147.** Exception finally:
```java
try {
    throw new RuntimeException();
} catch (Exception e) {
    System.out.print("catch ");
} finally {
    System.out.print("finally ");
}
```
(A) catch  (B) finally  (C) catch finally  (D) finally catch
**Ans: C**

---

**Q148.** Return in try-finally:
```java
public static int test() {
    try {
        return 1;
    } finally {
        return 2;   // OVERRIDES return!
    }
}
```
(A) 1  (B) 2  (C) Both  (D) Error
**Ans: B** — finally's return wins (bad practice!)

---

**Q149.** Constructor in interface (Java 8+):
```java
interface I {
    I() { }   // ???
}
```
(A) Valid  (B) Compile error — interfaces don't have constructors  (C) Warning  (D) Default impl
**Ans: B**

---

**Q150.** Final ULTIMATE OOP question:
```cpp
class Animal {
public:
    virtual void speak() = 0;
    virtual ~Animal() { cout << "~A "; }
};

class Dog : public Animal {
public:
    void speak() override { cout << "Woof "; }
    ~Dog() { cout << "~D "; }
};

class Puppy : public Dog {
public:
    void speak() override { cout << "Yip "; }
    ~Puppy() { cout << "~P "; }
};

int main() {
    Animal* a = new Puppy();
    a->speak();
    delete a;
}
```
(A) Yip ~P ~D ~A  (B) Yip ~A ~D ~P  (C) Woof ~D ~A  (D) Yip
**Trace:**
- a->speak() = Yip (virtual dispatch to most-derived)
- delete a = ~Puppy → ~Dog → ~Animal (reverse order)
**Ans: A**

---

# 🎯 ANSWER KEY (Q1-150)

```
Q1-25:    A B A C A A A B A B A B D A C A B A B A B A A B B
Q26-50:   A B B B A B B B B C C B A B A B A B A C B A A B B
Q51-75:   A A B A A B A C B A A A B B B B A A B B B C B B B
Q76-100:  C A C B A B A B B B B B B A A A B C B B B C B C B
Q101-125: A A A B B B B A A B B B A B B A B B A B C A C A C
Q126-150: A B D A B A B A B B B A B A B C A B B A C A A B A
```

---

# 💪 STUDY APPROACH

**Day 1:** Section A (Constructor/Destructor) — 25 problems
**Day 2:** Section B (Virtual/Overriding) — 25 problems
**Day 3:** Section C (Inheritance traces) — 30 problems
**Day 4:** Section D (Static/Access/Pitfalls) — 30 problems
**Day 5:** Section E (Tricky OOP) — 40 problems
**Day 6-7:** Re-do wrong answers
**Day 8:** Time yourself — 90 seconds per Q

**Target: 90%+ accuracy = Exam-ready for OOP code prediction**

---

## 🎯 What You Now Have for OOP:

1. **OOP Zero to Hero Exam Edition** — 3,637 lines, 125 topics + 150 MCQs
2. **OOP Code Output Prediction Master** — 150 code trace problems (this sheet)

**Total: 300+ OOP practice problems covering theory + code reading**

**Combined coverage:**
- ✅ All 4 pillars
- ✅ C++, Java, Python equivalents
- ✅ Constructor/destructor traces
- ✅ Virtual functions / polymorphism
- ✅ Multiple inheritance / diamond
- ✅ Access modifiers
- ✅ Static vs instance
- ✅ Common bugs (BREAKING outputs)
- ✅ Operator overloading
- ✅ Exception handling
- ✅ Lambdas / decorators / properties

**This is enough OOP material to ace any OOP question in the exam.** 🎯🚀
