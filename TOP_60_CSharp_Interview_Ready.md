# C# Interview Preparation Notes

## What is a Class?

A class is a user-defined type in C# that acts as a blue print for creating objects. It defines the properties and behaviour of an object.

class Student {
public string name;
public int age;

public void Display(){
Console.WriteLine(name);
Console.WriteLine(age);
}
}


## What is an Object?

An object is an instance of class. It represents an actual entity using the class.


## What is inheritance? Why it is important?

- Inheritance creates  relationship between two classes where child class will automatically get the properties of parent.

- Inheritance is good for : REUSABILITY and ABSTRACTION of code.


```csharp
public class Employee {} // Base/Parent/Super Class
```


```csharp
public class PermanentEmployee: Employee {}  // Child/Derived/Sub Class
```


## How to prevent a class from being Inherited?

By using the SEALED keyword in class

```csharp
	public sealed class Employee {

	}
```
after using SEALED keyword it can not be derived to other classes.


## What are the types of Inheritance?

- Single Inheritance
- Multiple Inheritance
- Multilevel Inheritance
- Hierarchical  Inheritance


### Single Inheritane

One child class inherits from one parent class.

```csharp
class Employee
{
    public void Work()
    {
        Console.WriteLine("Employee is working");
    }
}

class Developer : Employee
{
    public void Coding()
    {
        Console.WriteLine("Developer is coding");
    }
}
```


### Multiple Inheritane

Basically C# does not provide multiple inheritance of classes, but allow a class to implement multiple interfaces.

```csharp
interface IDeveloper
{
    void Coding();
}

interface ITester
{
    void Testing();
}

class Employee : IDeveloper, ITester
{
    public void Coding()
    {
        Console.WriteLine("Writing code");
    }

    public void Testing()
    {
        Console.WriteLine("Testing application");
    }
}
```


### Multilevel Inheritane

A class that inherits from another derived class. forming a chain.

```csharp
	class Employee {
		public void Work() {
			Console.WriteLine("Employee working");
		}
	}

	class Developer: Employee {
		public void Coding(){
			Console.WriteLine("Writing Code");
		}
	}

	class SeniorDeveloper : Developer {
		public void CodeReview(){
			Console.WriteLine("Reviewing Code");
		}
	}
```

```csharp
	SeniorDeveloper dev = new SeniorDeveloper();

	dev.Work();
	dev.Coding();
	dev.CodeReview();
```

### Hierarchical Inheritane

Multiple child class inherits from the same base/parent class.

```csharp
class Employee
{
    public void Work()
    {
        Console.WriteLine("Employee working");
    }
}

class Developer : Employee
{
    public void Coding()
    {
        Console.WriteLine("Writing code");
    }
}

class Tester : Employee
{
    public void Testing()
    {
        Console.WriteLine("Testing application");
    }
}


```


### What is polymorphism? What are its types?

Polymorphism is the ability of a variable , object or function to take on MULTIPLE FORM.
E.g. In english RUNNING word can be used for "running a race" or "running a business". In both the cases the meaning is different.

```csharp
public class HelloWorld {
    public static void Main(string[] args) {
        Console.WriteLine ("Try clicking the Run button.");

        Polymorphism poly = new Polymorphism();
        int num = poly.Add(10, 20);
        string str = poly.Add("Kumar", "Nahak");
                              Console.WriteLine(num);
                              Console.WriteLine(str);

    }
}

public class Polymorphism {
    public int Add(int a, int b) {
        // Console.WriteLine((a+b));
        return a+ b;
    }

    public string Add(string str1, string str2){
        // Console.WriteLine(a+b);
        return str1 +' ' + str2;
    }
}

```


### What is Encapsulation?

Encapsulation means wrapping of data and properties/methods into a single unit.
Encapsulation = Protecting the data from uncontrolled modification.

```csharp
public class Employee {
	private int Salary;

	public int SetSalary {
		get {
			return Salary;
		}

		set {
			Salary = value
		}
	}
}
```

```csharp

public class Employee
{
    public decimal Salary { get; private set; }

    public Employee(decimal salary)
    {
        UpdateSalary(salary);
    }

    public void UpdateSalary(decimal newSalary)
    {
        if (newSalary < 0)
        {
            throw new ArgumentException(
                "Salary cannot be negative");
        }

        Salary = newSalary;
    }
}
```


### What is method Overloading? in how many ways a method can be overloaded?

Method overloading is a type of polymorphism in which we can write multiple methods with same name in the same class, and all methods will work in different ways.

Its a compile time polymorphism.
Why its called compile time polymorphism, because .NET compiler(CLR) at the time of compiling or building the c# code to maching language  knows that the method with same names are different  and fo different things.

```csharp
		public class MethodOverloading {

			public int Add(int a, int b){ //Number of parameters are different
				return a + b;
			}

			public int Add(int a, int b, int c){
				return a + b +c;
			}

			public double Add(double a, double b, int c){ // Type of parameters are different
				return a + b + c;
			}

			public Add(double a, int, b, double c){ // Order of parameters are different
				return a +b +c'
			}

		}
```


### What is the differece between Overloading and Overriding ?

- Method Overloading
Method Overloading is a type of polymorphism, in which ca create multiple methods with the same name in the same class but each method will do different actions.

- Method Overriding
Method Overriding is having SAME NAME and SAME SIGNATURE but in diffent classes.

2.Method overloading will not use any such keywords.
2.Overriding uses VIRTUAL keyword for the base class and OVERRIDING for the derived class method.

3.Method overloading doesn't need inheritance. Itis in the same class.

3.Method Overriding NEEDS INHERITANCE (Base Class/Derived Clas). It not possible in the same class.

virtual → In the parent class to allow overriding.
override → In the child class to provide a new implementation.

```csharp
	public class BaseClass {
		public virtual void Greetings() { // Virtual keyword used here
			Console.WriteLine("Base Class Saying hello");
		}
	}

	public class DerivedClass: BaseClass {
			public override void Greetings() { //override keyword used here
				Console.WriteLine("Child Class Saying hello");
		}
	}

	static void Main(string[] args) {
		DerivedClass objDerivedClass = new DerivedClass();
		objDerivedClass.Greetings();
		Console.ReadLine();
	}

```


### What is the difference between Method Overriding and Method Hiding?

Method Overriding
-----------------
Method Overriding is having methods with the same method name and same signature but in different classes.

Method Hiding
-------------
In Method hiding, you can hide the implementation of base class from the derived class using NEW keyword and write its own implementation, it will not have any impact from the base class.

```csharp
	public class BaseClass {

		public void print(){
			Console.WriteLine("Parent Class printing");
		}
	}


	public class ChildClass : BaseClass{

		public new void print(){
			Console.WriteLine("Child Class printing")
		}

	}
```


### What are the adventages and limitations of OOPS?

Adventages of OOPS
- Reuse of code through inheritance.
- Flexibility through polymorphism.
- Security of data through Data hiding/Encapsulation.
- Simple to upgrade/scale from smaller to largere applications.
- Modularity for easier trobuleshooting.

Disadventage of OOPS

It is not suitable for small applications.


### What is difference between an Abstract class and an Interface?

1. Abstract class contains both DECLARATION and DEFINATION of methods.

2. Abstract class used keyword: ABSTRACT.
3. Abstract class can contain methods, fields, constructors and class members.
4. Abstract class does not supprt MULTIPLE INHERITANCE.

Interface

1. Interface contains only DECLARATION of methods.
2. Interface uses the keyword: INTERFACE
3. Interface only have methods and nothing else.
4. Interface support multiple inheritance.

```csharp
	public abstract class Employee {
		public Employee(){}

		private string Name;

		public abstract void Project(); // Method Declaration

		public void Role(){ // Method defined
			Console.WriteLine('An IT employee');
		}
	}
```

```csharp
	interface IEmployee { //here only method declaration is allowed
		public void Project();

		public void Manager();
	}
```


### When to use Interface and when to use Abstract class?

Abstract classes are used when some methods are concrete/defined and must be implemented in the same way in derived classes.

An Interface is good choice when you know a method has to be there, but it can be implemented differently by independent derived classes.

Note: Normally we prefere interface because it gives us the flexibility to modify the behaviour at later stage.


### Why to even create Interfaces?

We dont create interfaces just to declare methods. We create them to separe the code that uses a service from the code that implements it.


### Do interface can have Constructor?

No, here we are not creating a object that is reason we are not using constructor in the interface.


### Can you create an instance of Abstract class or interface?

No, we can not create an instace of Abstract class or interface.


### What are Access Specifier? What are default access modifier in a class?

Access specifiers are the keywords to specify the accessibility of a class, method, field, property.

The keywords are Public, private, Protected, Internal, PrtctedInternal.

default access modier is : Internal


### What is boxing and unboxing?

Boxing - Boxing is the process of converting from value type to refrence type.

Unboxing - Unboxing is the process of converting from reference type to value type.

```csharp
 class Main {

	static void Main(string[] args) {
		int num = 10;
		object obj = num; // Boxing
		int i = (int)obj; // Unboxing
	}

 }
```


### What is the difference between

string is IMMUTABLE in C#

it means if you defined a string then you could not modify it. Every time you assign as value it will create a new instance of the string.

```csharp
 class Main {

	// Here both the strings are different because it create different in the memory
	static void Main(string[] args) {
		 string str1 = "This course is belongs to DOTNET"

		 str1 = str1 + "or DOTNET Core"

		 Console.WriteLine(str1);
		 Console.ReadLine();
	}

 }
```

```csharp
 class Main {
	// here the string is refering to the same memory
	static void Main(string[] args) {
		StringBuilder str2 = new StringBuilder();
		str2.Append("DOTNET");
		str2.Append("Core");

		Console.WriteLine(str2);
		Console.ReadLine(str2);
	}

 }
```

Note: If you want to change/update the string multiple times then StringBuilder is the best choice for performance point of view. It will not require a new memory every time.


### What are the basic string operations in C#?

- Concatenate
- Replace
- Trim
- Contains


### What are nullable types?

Other variable types does not hold null values to make it hold nullable values we have following way to do that.

```csharp
 class Main {
 	static void Main(string[] args) {
		int num = null; // Invalid declaration

		Nullable<int> num2 = null; //valid declaration

		int? num3 = null; //valid declaration
	}

 }
```


### How to implement Exception Handling in C#?

In C# the EXCEPTION can be handled using the following way.

1. TRY - A try block is a block of code inside which any error can occur

2. CATCH - When any error occurs in TRY block then it is passed to catch block to handle it.

3. FINALLY - The finally block is used to execute a given set of statemtns, whether an exception is thrown or not thrown.

4. THROW - Inside the catch block you can use throw keyword to pass the stack strace to one level up.

```csharp
 public class HelloWorld {
    public static void Main(string[] args) {
        try {
                int i = 0;
                int j = 0;
                int k = i / j;
        }
        catch(Exception ex) {
                Console.Write("Catch called"+ ex);
                throw;
        }
        finally {
                Console.WriteLine("FInally Called");
                Console.ReadLine();
        }
    }
}
```


### Explain Generics in C#? When and why to use them?

Generics allow us to make classes and methods type-independent or type safe.

```csharp
	class Program {
		static void Main(string[] args){
			Example 1
			=========
			bool equal = Calculator.AreEqual("Interview", "Class");
			bool strEqual = Calculator.AreEqual(18, 18);

			Example 2
			=========
			bool equal = Calculator<string>.AreEqual("Interview", "Class");
			bool strEqual = Calculator<T>.AreEqual(18, 18);

		}
	}


	Example 1
	=========
	public class Calculator<T> {

		public static bool AreEqual(T val1, T val2) {
			return val1.Equals(val2)
		}

	}


	Example 2
	=========
	public class Calculator {

		public static bool AreEqual<T>(T val1, T val2) {
			return val1.Equals(val2)
		}

	}


```


### Can we execute multiple CATCH blocks?

No, We can write multiple catch block but only one out of them will execute.

If there is a chance that multiple errors may occur just to handle that we can wrtite so the error will be ignored and program will continue.


### What is finally block and when to use that?

Finally block will be executed IRRESPECTIVE of exception.
If there are any exception in the code then also the finally block will be call anyhow.


### Can we have TRY block without CATCH block?

Yes, We can have only try block without block but we have to have finally block then.


### What is the difference between "throw ex" and "throw"?

throw = Preserves original error location ✅
throw ex = May lose original error location ❌


### What are the loop types in C#

for → Known number of iterations.
while → Check first, execute later.
do-while → Execute first, check later.
foreach → Process every item in a collection.


### What is difference between "Continue" abd "Break" statement?

break → Immediately terminates the loop.
continue → Skips the remaining statements in the current iteration and moves to the next iteration.


### What is the difference between Array and ArrayList?

Array  	-> Array is STRONGLY typed. This means that an array can store only specific type of items/elements
- > Array can contain FIXED number of items

ArrayList 	-> ArrayList can store ANY type of elements/items.
- > ArrayList can store ANY number of items.

```csharp
	class program {
		int[] array;
		array = new int[10];

		array[0] = 1;
		array[1] = "Interview"; //here there will be a compile time error because array can take only one type of values
	}
```

```csharp
	class program {
		Arraylist arraylist;

		arraylist = new ArrayList();
		arraylist.Add(1);
		arraylist.Add("Interview");

	}
```


### Whatg is the difference between ArrayList and Hashtable?

Here only we can add the items to the list
```csharp
	class program {
		Arraylist arraylist;

		arraylist = new ArrayList();
		arraylist.Add(1);
		arraylist.Add("Interview");

	}
```

In case of hashtable we can store or add value as Key value pair later that can be accessed by using the same key.
```csharp
	class program {
		Hashtable hashtable = new Hashtable();

		hashtable.Add("Number", 1);
		hashtable.Add("Car", "BMW");

	}
```


### What are collections in C# and what are their types?

Collections in C# are used to store and manage multiple elements. They provide methods to add, remove, search, and access data.
Collections are mainly divided into generic and non-generic collections. C# also provides concurrent and immutable collections for specialized requirements.


### Generic Collections

Namespace: System.Collections.Generic

Generic collections are type-safe, meaning we specify the data type.

Examples:

List<T>
Dictionary<TKey, TValue>
HashSet<T>
Queue<T>
Stack<T>
LinkedList<T>


### Non-Generic Collections

Namespace: System.Collections

Non-generic collections generally store elements as object, so they can hold different data types.

Examples:

ArrayList
Hashtable
Queue
Stack


### Concurrent Collections

Namespace: System.Collections.Concurrent

Concurrent collections are designed for safe access from multiple threads.

Examples:

ConcurrentDictionary<TKey, TValue>
ConcurrentQueue<T>
ConcurrentBag<T>


### What is IEnumerable in  C#?

IEnumerable interface is used when we want to ITERATE among our collection clauses using a FOREAACH loop.

```csharp
using System;
using System.Collections.Generic;

class Program
{
    static void Main()
    {
        IEnumerable<string> employees = new List<string>
        {
            "Rahul",
            "Amit",
            "Kumar"
        };

        foreach (string employee in employees)
        {
            Console.WriteLine(employee);
        }
    }
}

```


### What is difference between IEnumerable and IEnumerator in C#?

IEnumerable → Provides an enumerator to iterate through a collection.
IEnumerator → Actually moves through the collection, one element at a time.


### Difference between IEnumerable and IQueryable in C#?

IQueryable is also like IEnumerable and is use to iterate sql query collection from data.

It it under SYSTEM.LINQ namespace


### What is difference between OUT and REF parameters?

ref → The variable must be initialized before passing it to a method.
out → The variable doesn't need to be initialized before passing it, but the method must assign it a value before returning normally.


### What is the purpose of PARAMS keyword?

A PARAMS keyword allows us to pass a variable number of arguments to a method explictly creating an array.

```csharp
using System;

class Program
{
    static int Add(params int[] numbers)
    {
        int sum = 0;

        foreach (int number in numbers)
        {
            sum += number;
        }

        return sum;
    }

    static void Main()
    {
        Console.WriteLine(Add(10, 20));

        Console.WriteLine(Add(10, 20, 30));

        Console.WriteLine(Add(10, 20, 30, 40));
    }
}
```


### What are constructors and what are its types?

- Constructor is a special METHOD of the class that is AUTOMATICALLY invoked when an instance of the class is created.
- The name of the constructor must be same as the class name , otherwise it will be hard to tidentify it from other methods.

1. Default constructor
2. Parametrized constructor
3. Copy constructor
4. Static constructor
5. private constructor


### DEFAULT CONSTRUCTOR - A constructor without any paramter is a Default constructor .

```csharp
	public class DefaultConstructor() {
		public DefaultConstructor(){
		Console.WriteLine("Default Constructor called!!");

		}
	}
```


### PARAMETERIZED CONSTRUCTOR - A constructor that has atleat one parameter is  Parametrized constructor

```csharp
	public class ParameterizedConstructor() {
		public ParameterizedConstructor(int a){
			Console.WriteLine("Default Constructor called!!" + a);
		}
	}
```


### Static CONSTRUCTOR - Static Constructor is used to be called before any static member of a class is called.

```csharp
	public class StaticConstructor() {
		static StaticConstructor(){
			Console.WriteLine("Static Constructor called!!");
		}

		public static void Print(){ // when this method is called in any class automatically the constructor will be called.
			Console.WriteLine("Static Print called!!");
		}
	}
```


### PRIVATE CONSTRUCTOR - When a constructor is created with a private specifier, it is not possible for other classes to derive from this class, neither it is possible to create an instance of the class

```csharp
	public class StaticConstructor() {
		static StaticConstructor(){
			Console.WriteLine("Static Constructor called!!");
		}

		public static void Print(){ // when this method is called in any class automatically the constructor will be called.
			Console.WriteLine("Static Print called!!");
		}
	}
```


### COPY CONSTRUCTOR - The constructor which creates an object b coppying variables from another object is called copy constructor.


### When to use Private constructor?

- Private constructor is a special instance constructor which is used in a class that contains only static members.
- Used in singleton class pattern.


### What is extension methods in C# and when to use them?

Extension metod allows you to add new methods in the existing class without modifying the source code of original class.


### What are Anonymous Delegates in C#?

In Anonymous delegate, you can create a delegate, but there is not need to declare the associated with it.


### What are the difference between Events and Delegates ?

Delegates - A delegate is a variable that holds the REFERENCE TO A METHOD OR its a POINTER TO A METHOD.
Events - Event is the action or a notification mechanism that depends on delegates.

An event is depend on the delegate and can not be created without delegates.

FUNCTION=>DELEGATE=>EVENT


### What is this keyword in C#? When to use it?

this keyword is used to refer to the CURRENT INSTANCE of the class.

this keyword avaoid the name confusion between class fields and constructor parameters.

```csharp
	public class HelloWorld {
		public static void Main(string[] args) {
			Console.WriteLine ("Try clicking the Run button.");

			Student std = new Student("Priya", 18);

			std.getDetails();
		}
	}

	class Student {

		public int age;
		public string name;

		public Student(string name, int age) {
			this.age = age;
			this.name = name;
		}

		public void getDetails() {
			Console.WriteLine(age+" "+name);
		}
	}
```


### What are multicast delegates ?

- A delegate is a variable that holds REFERENCE of a method or we can say its a pointer to a method.
- A multicast delegate is a delegate that holds the reference of more than one function.


### Example : 1

```csharp
	delegate void Calculator(int x, int y);

	public class HelloWorld {
		public static void Main(string[] args) {
		  Calculator calc = new Calculator(Add);
		  calc(5,6);
		}
		public static void Add(int a, int b) {
			Console.WriteLine(a+b);
		}

		public static void Mul(int a, int b) {
			Console.WriteLine(a*b);
		}
	}
```


### Example : 2

```csharp
	delegate void Calculator(int x, int y);

	public class HelloWorld {
		public static void Main(string[] args) {
		  Calculator calc = new Calculator(Add);
			calc += Mul;
		  calc(5,6);
		}
		public static void Add(int a, int b) {
			Console.WriteLine(a+b);
		}

		public static void Mul(int a, int b) {
			Console.WriteLine(a*b);
		}
	}
```


### What do you mean by delegate and when to use it ?

A delegate is a variable which holds REFERENCE to the method/function or its a POINTER to the method.

A delegate can refer more than one methods of same type of parameter and return type.

When to Use - When we need to pass a method as a parameter.


### Example:

```csharp
	delegate void Calculator(int x, int y);

	public class HelloWorld {
		public static void Main(string[] args) {
		  Calculator calc = new Calculator(Add);
		  calc(5,6);
		}
		public static void Add(int a, int b) {
			Console.WriteLine(a+b);
		}

		public static void Mul(int a, int b) {
			Console.WriteLine(a*b);
		}
	}
```


### What is static class and when to use it?

A static class is a class that can not be instantiated/Object can not be created and contains only static members(All members should be makred as static)


### Example

```csharp
	public static class TaxCalculator
	{
		public static decimal CalculateGST(
			decimal amount,
			decimal gstPercentage)
		{
			return amount * gstPercentage / 100;
		}

		public static decimal CalculateTotal(
			decimal amount,
			decimal gstPercentage)
		{
			decimal gst = CalculateGST(amount, gstPercentage);

			return amount + gst;
		}
	}
```


### What is the use of "using" keyword in C#?

using directive → Import namespace types.
using statement → Dispose resources automatically.

Using Directive: To access types from a namespace without writing their fully qualified names.
Using Statement: To automatically dispose of resources when they are no longer needed.


### What is difference between "IS" and "AS" operators?

is → Checks whether an object is compatible with a specified type.
as → Attempts to convert an object to a specified type and returns null if the conversion fails.

is → Check the type.
as → Try to convert.

```csharp
using System;

class Program
{
    static void Main()
    {
        object employee = "Rahul";

        if (employee is string)
        {
            Console.WriteLine("Employee is a string");
        }
        else
        {
            Console.WriteLine("Employee is not a string");
        }
    }
}
```

```csharp
	using System;

	class Program
	{
		static void Main()
		{
			object employee = "Rahul";

			string? name = employee as string;

			if (name != null)
			{
				Console.WriteLine(name);
			}
		}
	}
```


### What is the difference between "var" and "dynamic" in C#?

VAR - The type of the variable is decided by the compiler at the compile time.

DYNAMIC - The type of the variable is decided at the run time.

```csharp
	class Program
	{
		static void Main()
		{
			 var a = 10;

			 a = "Interview" // here it throws an error
		}
	}
```

```csharp
	class Program
	{
		static void Main()
		{
			 var a = 10;

			 a = "Interview" // here it will work due to the dynamic variable type
		}
	}
```


### What is the difference between "Readonly" and "Constant" variables?

ReadOnly
---------
Using readonly fields, we can assign values during DECLARATION as well as in constructor.
The value of readonly field can be changed.
Readonly fields can be created using readonly keyword
Readonly is a runtime constant that means its can be assigned a value on the constructor initialization

Constant
--------
Using const fields, we can assign values during DECLARATION not in later part.
The value of const can not be changed.
constant field can be created using const keyword.
Const is a compile time or build time constant.


### What is GAC?

GAC stands for GLOBAL ASSEMBLY CACHE.

GAC is the place where shared assemblies get stored in a system.


### What are the important components of .NET framework? what are their roles?

CLR - Stands for Common Language Runtime manages the execution of programs written in any language that uses .NET FRAMEWORK, It does  other various operations like Memory management, security check etc.

CTS - Stands for Common Type System It has a set of rules which state how data type should be declared, defined and used in the program.

CLS - Stands for Common Language Specification and it is subset of CTS. It defines a set of rules and restrictions that every language must follow which runs under .NET FRAMEWORK.

FCL - Stands for Framework Class Library it is a collection of classes, namespaces,  interfaces, and value types that are used for .NET applications.


### What is Enum keyword used for ?

An enum is a special "class" that represents a group of constants.


### What is Garbage Collection(GC) ?

Garbage collection is an automatic  memory management mechanism provided by .NET CLR.
It identifies the objects that are no longer reachable and reclaims their memory from the managed heap
The Garbage collection used 3 generations Generation 0, Generation 1, Generation 2 to manage short or long lived objects.

GC = Automatically cleans unused managed memory.

Dispose = Explicitly cleans up resources.


### What is Assembly? What are different types of assembly ?

Assembly is unit of deployment like EXE or a DLL.

When you create a code and build the solution then .Net Framework convert it into assembly which you can see inside the bin folder.

Types of Assembllies:-

- PRIVATE ASSEMBLY
- SHARED ASSEMBLY
- SATTELITE ASSEMBLY


### Can we force Garbage Collector to run ?

YES,

By using GC.COLLECT() but this is not a recommended way, it will try dispose all the objects that has created in the application.
So to do this we can use DISPOSE() method


### What is Process and Thread?

Process - Its an execution of a specific program/application. Its independent
Thread - Its a smallet unit of process that can be performed in an OS. They are linked with each other.


### What is difference between "Finalize" and "Finally" methods?

Finalize - This method is used for Garbage collection. So before destroying an object this is called as part of the clean up activity by GC.

Finally - Its an part of exception handling, its calls irrespective of exception occurred or not.


### What are Generations in garbage collection?

Generation is a mechanism to collect the short-lived objects more frequently than the longer lived object.


### What is difference between "Dispose" and "Finalize"?

Dispose = Clean up NOW.

Finalize = Cleanup fallback, timing unknown.

### What Is Managed Code?

Managed code is code whose execution is managed by CLR.

```csharp
public class Employee
{
    public string Name { get; set; }

    public void Display()
    {
        Console.WriteLine(Name);
    }
}
```
This is ordinary managed C# code.

### Why is it called managed?

Because CLR provides services such as:

Automatic memory management
Garbage collection
Type safety
Exception handling

### What Is Unmanaged Code?
Unmanaged code executes outside CLR's managed execution environment.

Examples include native C and C++ programs.

Consider this C++ example:

```cpp
int* number = new int(100);

delete number;
```
### C# Compilation Flow?

### Step 1: Write C# Code

### Step 2: C# Compiler Converts Code into IL

The C# compiler, commonly called Roslyn, compiles the source code into Intermediate Language (IL).

IL is not ordinary CPU machine code.

It is an intermediate instruction format understood by the .NET runtime.

The compiler also produces metadata describing types and members.

### Step 3: Assembly Is Generated

The compiler generates an assembly containing IL and metadata.

Examples:

MyApplication.dll
MyLibrary.dll

Assemblies contain information about the code, including type definitions and referenced members.

### Step 4: CLR Loads the Assembly

When the application executes, the .NET runtime loads the required assemblies and prepares the managed code for execution.

### Step 5: JIT Converts IL into Machine Code

JIT stands for Just-In-Time compiler.

It translates IL into native machine instructions that the CPU can execute.

For example:

public static int Add(int a, int b)
{
    return a + b;
}
 

The method's IL can be JIT-compiled into machine code when needed.

### Step 6: CPU Executes Machine Code

Finally, the processor executes the native instructions.

### Delegates, lambdas, reflection

Delegate:

A delegate is a type-safe reference to a method. It is commonly used for callbacks, event handling, and passing methods as parameters.

Lambda:

A lambda expression is a concise way to define an anonymous function. It is widely used with LINQ, delegates, and callbacks.

Reflection:

Reflection is a .NET feature that allows applications to inspect types, methods, properties, and metadata at runtime. It is useful for frameworks, dependency injection, serialization, and plugin systems.

### What is the difference between Static Class and Singleton?

Static Class: You cannot create an object. You access its members directly using the class name.
It is mainly used for utility functions.
Static Class = No Object

Singleton: You create one shared object and access functionality through that instance.
Singleton = One Shared Object















