We create a simple example is to illustrate our PLA recovery approach. Next, we present two fictitious variants. Variant_1 was initially developed from scratch and then Variant_2 was developed by reusing the former variant using opportunistic reuse. The approach steps are presented in the following subsections.

## Variant_1 source code analysis and extraction

```java
package package_X;

public class Class_A {
	private int test_1;
	
	public Class_A(Class_B B){
		test_1 = B.foo(); }
}
```