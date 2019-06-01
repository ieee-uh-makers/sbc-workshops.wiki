Two important types in python for organization variables are lists and dictionaries.

## Lists
A list is an ordered set of variables which supports insertion, removal, and sorting among other useful features. Lists allow use to create a single variable to contain n things, instead of creating n separate variables.

Without lists:
```python
name_1 = "Carroll"
name_2 = "Erin"
name_3 = "David"
name_4 = "Andrew"
```

With lists:
```python
names = ["Carroll", "Erin, "David", "Andrew"]
```

To access an element of a list, we use the index operator:

```python
name_2 = names[1]
print(name_2)
# Prints: "Erin"
```

Keep in mind that indexes in python are zero based, so the second element of the list is index one, and the first element of the list index zero.

Lists are not static objects, we can change their order or insert and remove items from them.

```python
a_list = [0, 1, 2, 3]
a_list.append(4)
print(a_list)
# Prints: [0, 1, 2, 3, 4]

a_list.reverse()
print(a_list)
# Prints: [4, 3, 2, 1, 0]

a_list.insert(0, 5)
print(a_list)
# Prints: [5, 4, 3, 2, 1, 0]

print(len(a_list))
# Prints: 6
```

We can also combine two lists using `.extend`:

```python
a_list.extend([-1, -2, -3, -4, -5])
print(a_list)
# Prints: [5, 4, 3, 2, 1, 0, -1, -2, -3, -4, -5]
```

## Dictionaries
In simplest terms, a dictionary maps one thing to another. For instance we could map English words to Spanish:

```python
translate = {'one': 'uno', 'two': 'dos', 'three': 'tres'}
print(translate['one'])
# Prints: 'uno'

print(len(translate))
# Prints: 3
```

Dictionaries can contains lists, and even other dictionaries within them:

```python
robot = {'sensors': ['camera', 'encoders', 'proximity'], 
         'actuators': {'arms': ['left', 'right'], 'motors': ['left', 'right']}

print(robot['actuators']['arms'])
# Prints: ['left', 'right']
```

Dictionaries are one of the most effective ways to organize the storing and passive of information in python.