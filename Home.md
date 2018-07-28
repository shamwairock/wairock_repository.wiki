# Visual Studio / C#.NET Knowledge 

## 1 Difference between Build and Rebuild
Build performs an incremental build. Build will look at the files that have been modified since the last successful compile and it will only build code files which have changed.

Rebuild will recompile everything.This will delete all currently compiled files (i.e., exe and DLLs) and will build everything from scratch, irrespective of if there is code change in the file or not.

## 2 Difference between Reference Type and Value Type
A Value Type holds the data within its own memory allocation and a Reference Type contains a pointer to another memory location that holds the real data. Reference Type variables are stored in the heap while Value Type variables are stored in the stack.
### [ValueType vs ReferenceType Example](http://net-informations.com/faq/general/valuetype-referencetype.htm)

### Value Type:
A Value Type stores its contents in memory allocated on the stack. When you created a Value Type, a single space in memory is allocated to store the value and that variable directly holds a value. If you assign it to another variable, the value is copied directly and both variables work independently. Predefined datatypes, structures, enums are also value types, and work in the same way. Value types can be created at compile time and Stored in stack memory, because of this, Garbage collector can't access the stack.

### Reference Type:
Reference Types are used by a reference which holds a reference (address) to the object but not the object itself. Because reference types represent the address of the variable rather than the data itself, assigning a reference variable to another doesn't copy the data. Instead it creates a second copy of the reference, which refers to the same location of the heap as the original value. Reference Type variables are stored in a different area of memory called the heap. This means that when a reference type variable is no longer used, it can be marked for garbage collection. Examples of reference types are Classes, Objects, Arrays, Indexers, Interfaces etc.

### String is a immutable reference type. 
Immutable means, it cannot be changed after it has been created. Every change to a string will create a new string. This is why all of the String manipulation methods return a string.

For an example, an integer (System.Int32 ) has a fixed memory size(4 bytes) of Value range -2,147,483,648 through 2,147,483,647. Hence, an integer can be stored on the Stack (i.e. fixed memory). Alternatively, a String does not have a pre-defined memory size and it can be huge(the value range may be 0 to approximately 2 billion Unicode characters), so it requires dynamic memory allocation.

When a String object is created, the actual value is stored within dynamic memory, or on the Heap.

Reference types have some overhead on construction and destruction and garbage collection, because they are created on the heap. Value types on the other hand have overhead on method calls (if the data size is larger than a pointer), because the whole object is copied rather than just a pointer. Because strings can be much larger than the size of a pointer, they are designed as reference types.

## 3 System Exception vs Application Exception
System exceptions are derive directly from a base class System.SystemException. A System level Exception is normally thrown when a nonrecoverable error has occurred.
Application exceptions can be user defined exceptions thrown by the application. If you are designing an application that needs to create its own exceptions class, you are advised to derive custom exceptions from the System.ApplicationException class. It is typically thrown when a recoverable error has occurred.

## Var vs Dynamic Variable
### var
Statically typed – This means the type of variable declared is decided by the compiler at compile time.
Errors are caught at compile time.

### dynamic
Dynamically typed – This means the type of variable declared is decided by the compiler at run time.
Errors are caught at runtime.

## 4 Difference between Func and Action
Action is a delegate (pointer) to a method, that takes zero, one or more input parameters, but does not return anything.

Func is a delegate (pointer) to a method, that takes zero, one or more input parameters, and returns a value (or reference).

## 5 Difference between Git Fetch and Git Pull
Fetch - Download latest to the intermediate local directory.
Pull - Download latest and merge into the solution source. (Bring local branch up-to-date)

## 6 Using lock statement
Allow only one thread to be executed at any point of time. This can prevent race condition issue.

## 7 Difference between return and yield
The only difference between yield and return is whenever yield statement is encountered in a function, the execution of function is suspended and a value is send back to the caller but because of yield whenever the function is called again, the execution of function begin where it left off previously. When resumed, the function continues execution immediately after the last yield run. Thus yield allows a function to produce a series of values over time. The only requirement for yield return statement is that the function containing yield should return an IEnumerable and no matter from where that function is called it should be called from an iteration block i.e foreach statement.

`static void Main(string[] args)
        {
            Console.WriteLine(SimpleReturn());
            Console.WriteLine(SimpleReturn());
            Console.WriteLine(SimpleReturn());

            YieldReturn().ToList().ForEach(Console.WriteLine);

            Console.ReadKey();
        }

        static int SimpleReturn()
        {
            return 1;
            return 2;
            return 3;
        }

        static IEnumerable<int> YieldReturn()
        {
            Console.WriteLine("Step 1");
            yield return 1;

            Console.WriteLine("Step 2");
            yield return 2;

            Console.WriteLine("Step 3");
            yield return 3;

            Console.WriteLine("Step 4");
        }`

Output
1
1
1
Step 1
Step 2
Step 3
Step 4
1
2
3

# 