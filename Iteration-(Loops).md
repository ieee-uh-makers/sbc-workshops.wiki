Do not repeat yourself. In software development, following this principal almost always leads to less work for yourself in the present and the future. Looping / Iteration is perhaps the best way to avoid repeating yourself for certain types of problems. Lets look at an example.

A coffee shop keeps track of how many sales they have made of each of their 10 beverages:

| item                | sold |
|---------------------|------|
| coffee              | 5    |
| cappuccino          | 10   |
| latte               | 3    |
| americano           | 4    |
| espresso            | 20   |
| flat_white          | 2    |
| frappe              | 29   |
| quiche              | 6    |
| crescent            | 4    |
| turkey_bacon_muffin | 9    |

Say we want find the total number of products sold. First, lets take a look at how this would be done without looping:

```python
coffee = 5
cappuccino = 10
latte = 3
americano = 4
espresso = 20
flat_white = 2
frappe = 29
quiche = 6
crescent = 4
turkey_bacon_muffin = 9

total_sold = coffee + cappuccino + latte + americano + espresso + flat_white + frappe + quiche + crescent + turkey_bacon_muffin
print(total_sold)
# Prints: 92
```

Wow, that was really annoying. Thankfully with iteration and lists this is a trivial problem to solve. Lets create a list with the number of items sold for each item, and then use iteration to solve the problem.

## For Loop
```python
items = [5, 10, 3, 4, 20, 2, 29, 6, 4, 9]
total_sold = 0
for item in items:
    total_sold = total_sold + item
print(total_sold)
# Prints: 92
```

This is called a **for loop** in python. Its not only limited to lists either! Lets take a look at doing the same thing with a dictionary:

```python
items = {'coffee': 5,
         'cappuccino': 10,
         'latte': 3,
         'americano': 4,
         'espresso': 20,
         'flat_white': 2,
         'frappe': 29,
         'quiche': 6,
         'crescent': 4,
         'turkey_bacon_muffin': 9}

total_sold = 0
for name in items:
    print("Sold %d %s" % (items[name], name))
    total_sold = total_sold + items[name]
print("Total: %d" % total_sold)
```

This outputs the following:
```
Sold 5 coffee
Sold 10 cappuccino
Sold 3 latte
Sold 4 americano
Sold 20 espresso
Sold 2 flat_white
Sold 29 frappe
Sold 6 quiche
Sold 4 crescent
Sold 9 turkey_bacon_muffin
Total: 92
```

The advantage of using the dictionary is it explicitly assigns a number sold to the item, whereas the list you have to remember which index belongs to which item.

## While Loop
Let's take a look at a style of looping that is familiar to most people who have taken an intro to programming class: the while loop!

The main idea of a while loop is to continue looping until some condition is not satisfied. Say we wanted to run some line of code 10 times:

```python
counter = 0
while counter < 10:
    # Line of code
    print("Inside Loop: %d" % counter)
    counter = counter + 1
print("Outside Loop: %d" % counter)
```

This outputs:
```
Inside Loop: 0
Inside Loop: 1
Inside Loop: 2
Inside Loop: 3
Inside Loop: 4
Inside Loop: 5
Inside Loop: 6
Inside Loop: 7
Inside Loop: 8
Inside Loop: 9
Outside Loop: 10
```

As you can see, while counter was less than 10 we remained in the loop, and once it reached ten the loop ended. We can also use a True / False condition for the loop:

```python
counter = 0
keep_looping = True
while keep_looping:
    print("Inside Loop: %d" % counter)
    counter = counter + 1
    
    if counter >= 10:
        keep_looping = False
print("Outside Loop: %d" % counter)
```

Once again, the output is:

```
Inside Loop: 0
Inside Loop: 1
Inside Loop: 2
Inside Loop: 3
Inside Loop: 4
Inside Loop: 5
Inside Loop: 6
Inside Loop: 7
Inside Loop: 8
Inside Loop: 9
Outside Loop: 10
```

Sometimes it's helpful to exit a loop before the condition is met. Python provides a `break` statement for this:

```python
counter = 0
while True:
    # Line of code
    print("Inside Loop: %d" % counter)
    counter = counter + 1
    if counter >= 10:
        break
print("Outside Loop: %d" % counter)
```

This has the same output as the two loops above. Clearly there are many different ways to express a loop, and the method you choose should be based on the nature of the specific problem.