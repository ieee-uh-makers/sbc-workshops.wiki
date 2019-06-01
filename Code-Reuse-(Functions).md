Loops help us not repeat ourselves when solving problems involving repetition. But what if we a piece of code that needs to be run multiple times but it is mixed throughout the code in different places? Lets take a look at an example without functions:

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
    total_sold += items[name]
print("Initial Total: %d" % total_sold)

print("Sold 5 coffees!")
items['coffee'] += 5
total_sold += 5
print("New Total: %d" % total_sold)
    

print("Sold 3 espresso!")
items['espresso'] += 5
total_sold += 5
print("New Total: %d" % total_sold)

    
print("Sold 5 quiche!")
items['quiche'] += 5
total_sold += 5
print("New Total: %d" % total_sold)
```

This outputs:
```
Initial Total: 92
Sold 5 coffees!
New Total: 97
Sold 3 espresso!
New Total: 102
Sold 5 quiche!
New Total: 107
```

Clearly we are repeating ourselves. Lets break down the repeated part of the code into a function so we can easily reuse it:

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

initial_total_sold = 0
for name in items:
    initial_total_sold += items[name]
print("Initial Total: %d" % initial_total_sold)

def track_sale(product, quantity, current_total_sold):
    print("Sold %d %s!" % (quantity, product))
    items[product] += quantity
    current_total_sold += quantity
    print("New Total: %d" % current_total_sold)
    return current_total_sold

new_total_sold = track_sale('coffee', 5, initial_total_sold)
new_total_sold = track_sale('espresso', 3, new_total_sold)
new_total_sold = track_sale('quiche', 5, new_total_sold)
```

This outputs:

```
Initial Total: 92
Sold 5 coffee!
New Total: 97
Sold 3 espresso!
New Total: 100
Sold 5 quiche!
New Total: 105
```

There is a lot to unpack here, so lets take it line by line. First lets focus on the function header:

```python
def track_sale(product, quantity, current_total_sold):
```

The def keyword tells python we want to create a function named track_sale, which take the arguments (inputs) product, quantity, and current_total_sold.

```python
    print("Sold %d %s!" % (quantity, product))
    items[product] += quantity
    current_total_sold += quantity
    print("New Total: %d" % current_total_sold)
```

This simply takes the arguments passed to the function and does does things with them using normal python code.

```python
    return current_total_sold
```

Here we return the new total items sold to the caller. The caller looks like this:

```python
new_total_sold = track_sale('coffee', 5, initial_total_sold)
```

`new_total_sold` takes on the value of `current_total_sold` returned from the function `track_sale`. `'coffee'`, `5`, and `initial_total_sold` are the arguments we pass into the function which map to the names defined by the function in the same order. Functions are a useful way of letting us express repeated sequences of code in a compact way. An additional benefit of this is only having to modify one part of the code to change how every call to it behaves.

It's also possible to have functions that take no arguments or return nothing. For instance, say we wanted to print out a warning message for various system failures:

```python
def warning():
    print("!!!!!!!!!!!!!!!!!!!!!!!")
    print("SYSTEM FAILURE DETECTED")
    print("!!!!!!!!!!!!!!!!!!!!!!!")

warning()
```

Functions can also have default arguments which unless specified by the caller take on a particular value.

```python
def warning(failure="SYSTEM"):
    print("!!!!!!!!!!!!!!!!!!!!!!!")
    print("%s FAILURE DETECTED" % failure)
    print("!!!!!!!!!!!!!!!!!!!!!!!")
    
warning()
warning("MEMORY")
warning(failure="PROCESSOR")
```

This prints out:

```
!!!!!!!!!!!!!!!!!!!!!!!
SYSTEM FAILURE DETECTED
!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!
MEMORY FAILURE DETECTED
!!!!!!!!!!!!!!!!!!!!!!!
!!!!!!!!!!!!!!!!!!!!!!!
PROCESSOR FAILURE DETECTED
!!!!!!!!!!!!!!!!!!!!!!!
```
