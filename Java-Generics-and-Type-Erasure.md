
1. Generic methods are those methods that are written with a single method declaration and can be called with arguments of different types. 

2. Generics were added to Java to ensure type safety and to ensure that generics wouldn't cause overhead at runtime, the compiler applies a process called type erasure on generics at compile time.

3. T - type parameters

4. **Type erasure** removes all type parameters and replaces it with their bounds or with Object if the type parameter is unbounded. Thus the bytecode after compilation contains only normal classes, interfaces and methods thus ensuring that no new types are produced. Proper casting is applied as well to the Object type at compile time.

5. Wildcards - bounded Generics
   <T extends Number & Comparable>

