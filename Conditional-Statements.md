Condition statements are ways to only execute statements when a certain condition holds. The most common example is the if statement: 

```python
a = True
if a:
    print("a is True!")
else:
    print("a is False!")
``` 
This results in `a is True` being printed. Try setting a to False and running the code for yourself.

The next example shows how we can handle variables with more possible values than just `True` or `False`:

```python
a = 0
if a == 0:
    print("a = 0")
elif a == 1:
    print("a = 1")
elif a == 2:
    print("a = 2")
else:
    print("a is not equal ")
``` 

This results in `a = 0` being printed. Try setting a to values other than zero and observing which statement ends up being executed. 

Note that we could also use the not equals operator to modify the expression logic: `!=`:

```python
a = 10
if a != 0:
    print("a != 0")
```

This results in `a != 0` being printed.

## Inequalities
Next lets consider an example where values can be expressed as an inequality:

```python
a = 1.5
if 1 < a < 2:
    print("a is between 1 and 2")
else:
    print("a is less than 1 or greater than 2")
```

This results in `a is between 1 and 2` being printed.

We can also express this as two different inequalities if we want to know whether a is less than 1 or greater than 0:

```python
a = 1.5
if 1 < a:
    print("a is greater than 1")
elif a < 2:
    print("a is less than 2")
else:
    print("a is between 1 and 2")
```

This results in `a is between 1 and 2` being printed.

## Compound Conditionals
Python lets us connect multiple conditionals together in the same statement:

```python
a = 1.5
b = 2
c = 3.5

if a > 1 and b < 3 and c < 4:
    print("The above expression is equivalent to True")
else:
    print("The above expression is equivalent to False")
```

This results in `The above expression is equivalent to True` being printed. 

Expressions in python are evaluated left to right:

```python
a = 1.5
b = 100
c = 3.5

if a > 1 and b < 3 and c < 4:
    print("The above expression is equivalent to True")
else:
    print("The above expression is equivalent to False")
```

This results in `The above expression is equivalent to False` being printed, and `c < 4` is never evaluated. Note that we can also use the keywords `or` and `not` to modify the logic of the expression.

When dealing with both and & or operations, expressions can be grouped with parenthesis to affect the evaluation:

```python
a = True
b = False
c = True

if (a and b) or not c:
    print("The above expression is equivalent to True")
else:
    print("The above expression is equivalent to False")
```

This results in `The above expression is equivalent to False` being printed.