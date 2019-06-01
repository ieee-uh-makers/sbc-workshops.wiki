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
```

Keep in mind that indexes in python are zero based, so the second element of the list is index one, and the first element of the list index zero.