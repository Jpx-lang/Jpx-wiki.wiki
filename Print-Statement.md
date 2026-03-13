# Print Statement

The `Print` statement is used to display output in a JPX program.

It allows scripts to show text, variables, and expressions in the console.

---

# Basic Usage

The simplest way to print text is:

```jpx
Print "Hello World";
```

Output:

```
Hello World
```

---

# Printing Variables

You can print the value of a variable.

Example:

```jpx
name = "Alice";

Print name;
```

Output:

```
Alice
```

---

# String Interpolation

JPX allows inserting variables inside strings using `$`.

Example:

```jpx
name = "Alice";

Print "Hello $name";
```

Output:

```
Hello Alice
```

This makes it easy to combine text and variable values.

---

# Printing Multiple Values

You can print different values by combining them.

Example:

```jpx
name = "John";
age = 25;

Print "Name: $name";
Print "Age: $age";
```

Output:

```
Name: John
Age: 25
```

---

# Printing Expressions

JPX can also print expressions.

Example:

```jpx
a = 5;
b = 3;

Print a + b;
```

Output:

```
8
```

---

# Example Program

```jpx
Global [name = "Developer"];
score = 100;

Print "User: $name";
Print "Score: $score";
```

Output:

```
User: Developer
Score: 100
```

---

# Notes

- `Print` is used to display output to the console
- Strings must be written inside quotes `" "`
- Variables can be inserted using `$`

The `Print` statement is one of the most commonly used features in JPX scripts.