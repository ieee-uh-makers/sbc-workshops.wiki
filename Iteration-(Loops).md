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

```python
items = [5, 10, 3, 4, 20, 2, 29, 6, 4, 9]
total_sold = 0
for item in items:
    total_sold = total_sold + item
print(total_sold)
# Prints: 92
```

This is called a for loop in python. Its not only limited to lists either! Lets take a look at doing the same thing with a dictionary:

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