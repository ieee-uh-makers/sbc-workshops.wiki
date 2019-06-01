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
