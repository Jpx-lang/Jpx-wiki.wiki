# Variables

Variables are used to store values in a JPX script.  
JPX supports two ways to create variables:

- Using `Global`
- Using direct assignment

---

# Global Variables

Global variables are declared using the `Global` keyword.

They can be accessed anywhere in the script.

Example:

```jpx
Global [name = "john"];
Global [age = 21];

Print "Name: $name";
Print "Age: $age";
```

Output:

```
Name: john
Age: 21
```

Global variables are useful when a value must be shared across the entire script.

---

# Direct Variable Assignment

JPX also allows creating variables directly without using `Global`.

Example:

```jpx
name = "john";
age = 21;

Print "Name: $name";
Print "Age: $age";
```

This is commonly used in simple scripts.

---

# Variable Types

JPX variables can store different types of values.

### String

```jpx
name = "Alice";
message = "Hello World";
```

### Number

```jpx
age = 21;
score = 100;
```

### Boolean

```jpx
isAdmin = true;
isRunning = false;
```

---

# Using Variables in Strings

Variables can be inserted inside strings using `$`.

Example:

```jpx
name = "Alice";

Print "Hello $name";
```

Output:

```
Hello Alice
```

---

# Best Practices

For better code readability:

- Use `Global` when the variable should be accessible everywhere
- Use direct assignment for simple scripts
- Use clear variable names

Example:

```jpx
Global [username = "developer"];
score = 100;

Print "User: $username";
Print "Score: $score";
```

---

Variables are one of the most basic components of the JPX language and are used in almost every script.