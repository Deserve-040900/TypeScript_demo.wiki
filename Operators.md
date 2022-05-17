## What is an Operator ?

An operator defines some function that will be performed on the data. The data on which operators work are called operands.
Here 7 + 5 = 12, the values 7, 5, and 12 are **operands**, while + and = are **operators**.

The major operators in TypeScript can be classified as
* Arithmetic operators
* Logical operators
* Relational operators
* Bitwise operators
* Assignment operators
* Ternary/conditional operator
* String operator
* Type Operator

## Arithmetic Operators

| Operator  |  Description  |  Example |
| --------- | ------------- | ---------- |
| + (Addition) | returns the sum of the operands | a + b is 15 |
| - (Subtraction) | returns the difference of the values | a - b is 5 |
| * (Multiplication) | returns the product of the values | a * b is 50 |
| / (Division) | performs division operation and returns the quotient | a / b is 2 |
| % (Modulus) | performs division operation and returns the remainder | a % b is 0 |
| ++ (Increment) | Increments the value of the variable by one | a++ is 11 |
| -- (Decrement) | Decrements the value of the variable by one | a-- is 9 |

## Relational Operators

Relational Operators test or define the kind of relationship between two entities. Relational operators return a Boolean value, i.e., true/ false.

| Operator  |  Description  |  Example |
| --------- | ------------- | -------- |
| >  |  Greater than  |  (A > B) is False |
| <  |  Lesser than  |  (A < B) is True |
| >=  |  Greater than or equal to  |  (A >= B) is False |
| <=  |  Lesser than or equal to  |  (A <= B) is True |
| ==  |  Equality  |  (A == B) is false |
| !=  |  Not equal  |  (A != B) is True |

## Logical Operators

Logical Operators are used to combining two or more conditions. Logical operators to return a Boolean value.

| Operator  |  Description  |  Example |
| --------- | ------------- | -------- |
| && (And)  | The operator returns true only if all the expressions specified return true | (A > 10 && B > 10) is False |
| ll (OR)   | The operator returns true if at least one of the expressions specified return true | (A > 10 ll B >10) is True |
| ! (NOT)   | The operator returns the inverse of the expression’s result. For E.g.: !(>5) returns false | !(A >10 ) is True |

## Bitwise Operators

| Operator  |  Description  |     Example    |
| --------- | ------------- | -------------- |
| & (Bitwise AND) | It performs a Boolean AND operation on each bit of its integer arguments. | (A & B) is 2 |
| l (BitWise OR) | It performs a Boolean OR operation on each bit of its integer arguments. | (A | B) is 3 |
| ^ (Bitwise XOR) | It performs a Boolean exclusive OR operation on each bit of its integer arguments. Exclusive OR means that either operand one is true or operand two is true, but not both. | (A ^ B) is 1 |
| ~ (Bitwise Not) | It is a unary operator and operates by reversing all the bits in the operand. | (~B) is -4 |
| << (Left Shift) | It moves all the bits in its first operand to the left by the number of places specified in the second operand. New bits are filled with zeros. Shifting a value left by one position is equivalent to multiplying it by 2, shifting two positions is equivalent to multiplying by 4, and so on. | (A << 1) is 4 |
| >> (Right Shift) | Binary Right Shift Operator. The left operand’s value is moved right by the number of bits specified by the right operand. | (A >> 1) is 1 |
| >>> (Right shift with Zero) | This operator is just like the >> operator, except that the bits shifted in on the left are always zero. | (A >>> 1) is 1 |

## Assignment Operators

| Operator  |  Description  |  Example |
| --------- | ------------- | -------- |
| = (Simple Assignment) | Assigns values from the right side operand to the left side operand | C = A + B will assign the value of A + B into C
| += (Add and Assignment) | It adds the right operand to the left operand and assigns the result to the left operand. | C += A is equivalent to C | = C + A
| -= (Subtract and Assignment) | It subtracts the right operand from the left operand and assigns the result to the left operand. | C -= A is equivalent to C = C - A
| *= (Multiply and Assignment) | It multiplies the right operand with the left operand and assigns the result to the left operand. | C *= A is equivalent to C = C * A
| /= (Divide and Assignment) | It divides the left operand with the right operand and assigns the result to the left operand. |    |

## Miscellaneous Operators

#### The negation operator (-) 

*Changes the sign of a value. Let’s take an example*
```ts
var x:number = 4 
var y = -x; 
console.log("value of x: ",x);   //outputs 4 
console.log("value of y: ",y);   //outputs -4
```

#### String Operators: Concatenation operator (+) 

*The + operator when applied to strings appends the second string to the first. The following example helps us to understand this concept*
```ts
var msg:string = "hello"+"world" 
console.log(msg)
```

#### Conditional Operator (?)

*This operator is used to represent a conditional expression. The conditional operator is also sometimes referred to as the ternary operator.*
```code
Test ? expr1 : expr2
```
* **Test** − refers to the conditional expression
* **expr1** − value returned if the condition is true
* **expr2** − value returned if the condition is false 

#### typeof operator

*It is a unary operator. This operator returns the data type of the operand. Take a look at the following example*
```ts
var num = 12 
console.log(typeof num);   //output: number
```