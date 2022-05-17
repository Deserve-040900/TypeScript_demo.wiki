## Variable Declaration in TypeScript

* Declare its **type and value** in one statement.
```ts
var [identifier] : [type-annotation] = value ;   // var name:string = ”mary”;
```
* Declare its **type but no value**. In this case, the variable will be set to undefined.
```ts
var [identifier] : [type-annotation] ;   // var name:string;
```
* Declare its **value but no type**. The variable type will be set to the data type of the assigned value.
```ts
var [identifier]  = value ;   // var name = ”mary”;
```
* Declare **neither value not type**. In this case, the data type of the variable will be any and will be initialized to undefined.
```ts
var [identifier] ;   // var name;
```
## Type Assertion in TypeScript

TypeScript allows changing a variable from one type to another. TypeScript refers to this process as Type Assertion. The syntax is to put the target type between < > symbols and place it in front of the variable or expression. The following example explains this concept
```ts
var str = '1' 
var str2:number = <number> <any> str   //str is now of type number 
console.log(typeof(str2))
```
## TypeScript Variable Scope
_**Global Scope**_ − Global variables are declared outside the programming constructs. These variables can be accessed from anywhere within your code.

_**Class Scope**_ − These variables are also called fields. Fields or class variables are declared within the class but outside the methods. These variables can be accessed using the object of the class. Fields can also be static. Static fields can be accessed using the class name.

_**Local Scope**_ − As the name suggests, local variables are declared within the constructs like methods, loops, etc. Local variables are accessible only within the construct where they are announced.

```ts
var global_num = 12    //global variable 
class Numbers { 
   num_val = 13;     //class variable 
   static sval = 10;    //static field 
   
   storeNum():void { 
      var local_num = 14;    //local variable 
   } 
} 
console.log("Global num: "+global_num)  
console.log(Numbers.sval)   //static variable  
var obj = new Numbers(); 
console.log("Global num: "+obj.num_val) 
```