We create a simple example is to illustrate our PLA recovery approach. Next, we present two fictitious variants. Variant_1 was initially developed from scratch and then Variant_2 was developed by reusing the former variant using opportunistic reuse. The approach steps are presented in the following subsections.

- [Variant_1 source code analysis and extraction](#variant_1-source-code-analysis-and-extraction)
- [Variant_2 source code analysis and extraction](#variant_2-source-code-analysis-and-extraction)
- [Merge](#merge)


## Variant_1 source code analysis and extraction
We implemented a class called _Class_A_ that calls the method _foo()_ implemented by _Class_B}_.
```java
package package_X;

public class Class_A {
	private int test_1;
	
	public Class_A(Class_B B){
		test_1 = B.foo(); }
}
```

Next, we implemented the _Class_B_ constructor and the method _foo()_. We grouped classes _Class_A_ and _Class_B_ in the _package_X_.
```java
package package_X;

public class Class_B {
	public Class_B(){}
	
	int foo(){
		return 0; }
}
```

## Variant_2 source code analysis and extraction
TBD.

## Merge with PLAR tool
TBD.