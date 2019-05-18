Variables represent different types of data that programs process. A variable could be a number, some text, a list of variables.

## Types of Variables
* `bool` - `True` or `False`
* `int` - integers such as `-2, -1, 0, 1, 2`
* `float` - `3.14, 1.619`, etc
* `str` - String, `"Hello, World!"`, `"3.14"`, `"ABCD1234!@#$"`, `"MOM GET THE CAMERA!!!!111"`
* `list` - An ordered set of variables, can have mixed types. Example: `[0, 1, 2, 3, True, "Blue"]`
* `tuple` - An ordered set of variables which cannot be rearranged. Example: (224, 224, 3)
* `dict` - Key value pairs. For example, this could be a mapping from integers to strings representing the numbers such as `{0: 'zero', 1: 'one', 2: 'two', 3: 'three'}`. To get the string representation of the number zero, we could do `name_of_dict[0]`

## Assigning a Variable
```
a_bool = True
an_int = 5
a_float = 3.14
a_str = "wew"
a_list = [0, 1, 2, 3, 4, 5]
a_tuple = (224, 224, 3)
a_dict = {"red": (255, 0, 0), "blue": (0, 255, 0), "green": (0, 0, 255)}
```

## Printing Variables

+----------------------+----------------------+
| statement            | prints               |
+----------------------+----------------------+
| print(a_bool)        | `True`               |
+----------------------+----------------------+
| print(a_list)        | `[0, 1, 2, 3, 4, 5]` |
+----------------------+----------------------+
| print(a_list[2])     | `3`                  |
+----------------------+----------------------+
| print(a_dict["red"]) | `(255, 0, 0)`        |
+----------------------+----------------------+