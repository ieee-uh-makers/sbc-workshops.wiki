Condition statements are ways to only execute statements when a certain condition holds. The most common example is the if statement: 

```
a = True
if a:
    print("a is True!")
else:
    print("a is False!")
``` 
This results in `a is True` being printed. Try setting a to False and running the code for yourself.

The next example shows how we can handle variables with more possible values than just `True` or `False`:

```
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
