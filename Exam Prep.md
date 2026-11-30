Bunch of shit that might be useful in the exam
## Core Python 
All the bulshitty stuff with arrays and lists and whatnot
### Strings
Your normal ass strings 

```python
my_string = "Bleh"
```

Strings are technically just lists(arrays) of characters so you can do all of your standart python bullshit with them:

```python
my_string = "My little shmebulock"

print(my_string[1])    # y
print(my_string[-1])   # k
print(my_string[:5])   # My li
print(my_string[0::3]) # Mlt muc
print(my_string[::-1]) # kcolubemhs elttil yM
```
#### String Methods

> .strip() removes any whitespaces around the string
```python
my_string = "     Bleh\n "

print(f"|{my_string}|")
### Output:
#|     Bleh
# |

print(f"|{my_string.strip()}|") 
### Output: 
# |Bleh|

```

> .lower() puts the string to lowercase
```python
my_string = "Bleh"
print(my_string.lower()) # bleh
```

> .upper() puts the string to uppercase
```python
my_string = "Bleh"
print(my_string.upper()) # BLEH
```

> .split() turns the string into a list of words seperated by a defined separator (whitespaces by default)
```python
my_string = "some long ass sentence"
for word in my_string.split():
	print(word)
	
### Output:
# some
# long
# ass
# sentence

other_string = "sentence-separated-by-dashes"
for word in other_string.split('-'):
	print(word)

# sentence
# separated
# by
# dashes
```

> .replace() replaces a part of a string with something else
```python
my_string = "I sure love pineapples :)"
print(my_string.replace("pineapples", "Blood Sacrifice")) # I sure love Blood Sacrifice :)
```
### Sets 
Set items are unordered unchangeable and doesn't allow duplicates, they're useful for removing dupes

```python
my_set = {"bleh", "smock", "september"}
```

They're nice when you want to sort a list and remove duplicates in it: 

```python
my_list = [1, 1, 2, 3, 1, 123, 2, 9]
print(sorted(set(my_list))) # [1, 2, 3, 9, 123]
```

#### Set operations 

You can join sets with a union operator `|`

```python
my_set_1 = {1, 2, 3}
my_set_2 = {2, 4, 5}
my_set_3 = {7, 4, 8}

my_unionized_set = my_set_1 | my_set_2 | my_set_3
print(my_unionized_set) # {1, 2, 3, 4, 5, 7, 8}
```

You can find only the matching values with the intersection operator `&`

```python
my_set_1 = {4, 2, 3}
my_set_2 = {2, 4, 5}
my_set_3 = {2, 4, 8}

my_unionized_set = my_set_1 & my_set_2 & my_set_3
print(my_unionized_set) # {2, 4}
```

You can find only the unique values with the symetric difference operator `^`

```python
my_set_1 = {4, 2, 3}
my_set_2 = {2, 4, 5}

my_unionized_set = my_set_1 ^ my_set_2
print(my_unionized_set) # {3, 5}
```
### Dictionaries
You have a key, you use a key to access a variable. 

```python
some_dict = {
    "key1": "abrigado",
    "other_key": 123
}
```

A key can be any unchanging variable. the value can be anything 

You access it either via square brackets `[]` or `.get()` method:

```python
some_dict = {
    "key1": "abrigado",
    "other_key": 123
}

print(some_dict["key1"]) # dies if "key1" doesn't exist
print(some_dict.get("other_key", "bleh")) #if the "other_key" key did not exist it would instead give "bleh"
```

.get() is usually better

#### dictionary methods

> .keys() returns all keys as a list
```python
some_dict = {
    "key1": "abrigado",
    "other_key": 123
}

print(some_dict.keys()) # ["key1", "other_key"] 
```

> .values() returns all values as a list
```python
some_dict = {
    "key1": "abrigado",
    "other_key": 123
}

print(some_dict.values()) # ["abrigado", 123] 
```

> .items() returns all key-value pairs as tuples in a list
```python
some_dict = {
    "key1": "abrigado",
    "other_key": 123
}

print(some_dict.items()) # [('key1', 'abrigado'), ('other_key', 123)] 
```

you can iterate through all of them like so: 

```python

some_dict = {
    "key1": "abrigado",
    "other_key": 123
}

# for i, key in enumerate(some_dict): Would do the same thing as with .keys()
for i, key in enumerate(some_dict.keys()): 
    print(f"key {i}> {key}" )
# key 0> key1
# key 1> other_key

for i, value in enumerate(some_dict.values()): 
    print(f"value {i}> {value}" )
# value 0> abrigado
# value 1> 123

for i, (key, value) in enumerate(some_dict.items()): 
    print(f"key-value pair {i}> {key}:{value}" )
# key-value pair 0> key1:abrigado
# key-value pair 1> other_key:123

# enumerate() function just keeps track of the cycles, 

# here's an example without enumerate(): 
for key, value in some_dict.items(): 
	print(f"{key} <-> {value}" )
# key1 accessses abrigado
# other_key accessses 123


```
## File Bullshit 
Everything to do with opening, reading and writing to any text files

### Reading Files
use `with open("FILE_LOCATION") as file_var:` to open the file for reading
`read()` method returns the entire file content

```python 
with open("data/some.txt") as f: 
    print(f.read())
```

you can also read the file line by line by iterating through the file variable 

>This adds the line counter to the start of each line and prints it out
```python
with open("data/some.txt") as f: 
    for i, line in enumerate(f): 
        print(str(i) + ":", line.strip())
		
# This does the same thing if you don't know what the enumerate function is
# with open("data/some.txt") as f: 
#     i = 0
#     for line in f: 
#         print(str(i) + ":", line.strip())
#         i += 1

```

### Creating Files

option "w" to write to a file (kinda like > in bash), this will overwrite a file if it already exists, and create a file if it doesn't

```python
with open("data/some_new.txt", "w") as f: 
    f.write("I like cheeze")
```

option "a" to append to a file (kinda like >> in bash) Appends shit to the end of the file

```python
with open("data/some_new.txt", "a") as f: 
    f.write("I even more cheeze")
```

option "x" creates an empty file

```python
f = open("data/some_empty_file.txt", "x")
# You technically don't have to assign it a variable
```

this will raise an error if a file already exists

## CSV Files 

You have to import the csv module at the top of the file for csv operations to work
```python
import csv
```

`csv.DictReader` returns an Iterator of arrays of cell values for each row

```python
with open("data/sample-simple.csv") as f:
    data = csv.reader(f)
    for row in data:
        print(row) # The row variable is a list here

# Output
# ['id', 'first_name', 'last_name', 'email', 'age', 'city', 'salary', 'joined']
# ['1', 'Liam', 'Williams', 'liam.williams1@example.net', '49', 'Riverside', '156973.24', '2020-04-18']
# ['2', 'Jane', 'Williams', 'jane.williams2@example.com', '71', 'Fairview', '50435.05', '2024-01-27']
```

`csv.DictReader` returns an Iterator of Dictionaries for each row
the keys for the dictionary values are taken from the top row of the csv file, the values are the cell values

```python
with open("data/sample-simple.csv") as f:
    data = csv.DictReader(f)
    for row in data: 
        print(row) # The row variable is a dictionary here

### output
# {'id': '1', 'first_name': 'Liam', 'last_name': 'Williams', 'email': 'liam.williams1@example.net', 'age': '49', 'city': 'Riverside', 'salary': '156973.24', 'joined': '2020-04-18'}
# {'id': '2', 'first_name': 'Jane', 'last_name': 'Williams', 'email': 'jane.williams2@example.com', 'age': '71', 'city': 'Fairview', 'salary': '50435.05', 'joined': '2024-01-27'}
# ...
```

Both of these return an iterator, not a list, to turn it into a list you have to do `list(csv.DictReader(file_variable))`

```python
with open("data/sample-simple.csv", "r") as f:
    data = list(csv.DictReader(f))
    print(data[0].get("first_name"))

### Output
# Liam
```

## Regex

You have to import the regex (re) module at the top of the file for regular expressions

```python
import re
```

### Regex Patterns
regex patterns can be stored in variables via making strings with `r` behind them.

> Example of an ip pattern for regex
```python
ip_pattern = r"\b\d{1,3}\.\d{1,3}\.\d{1,3}\.\d{1,3}\b"
```

#### Misc notes for patterns:

- `[a-z]` - A range from a to z
- `[a+be\-]` - a or + or b or e or - (this can be almost any set of characters)
- `{1,3}` - from 1 to 3 iterations of the character (or group of characters) 
	- example: \d{1,3} means it has to match from 1 to 3 digits
- `*` - 0 or more iterations of the character (or group of characters)
- `+` - 1 or more iterations of the character (or group of characters)
- `bla\b` - the end of the word is bla (doubla)
- `\bbla` - the begining of the word is bla (blaber)
- `\w` - any alphanumeric character and underscore 
- `\d` - digits
- `\.` - any character (except the newline char)
- `^` - start of string
- `$` - end of string
### Regex Functions
Searching for at least one match in strings with regex

```python
import re 

pattern = r"\w*g\b" # Word that ends with g
text = "Some long string of pog"

result = re.search(pattern, text) # Will return a match object if finds anything, "None" otherwise

if result:                # Outputs: 
    print(result.string)  # Some long string of pog
    print(result.group()) # long
    print(result.span())  # (5, 9)
```

Finding multiple matches with regex (same text, same pattern)

```python 
result = re.findall(pattern, text) # Will return a list of all matched patterns
print(result)  # ["long", "string", "pog"]
```

Changing strings with regex (I'm not sure if this would be needed in the exam)

```python
import re

pattern = r"\w*g\b" # Word that ends with g
substitute = "asperagus" 
text = "Some long string of pog"

# Will return a string where every *pattern in *text is substituted with the *substitute string
result = re.sub(pattern, substitute, text) 
print(result)  # Some asperagus asperagus of asperagus
```

### Regex Groups
You can group the results of pattern searches with () inside of the pattern and then use them separately

>Example of a pattern that has groups
```python
pattern = r"([\w\.]+)@(\w+)\.([\w\.]+)"
text = "some.mail.address@example.co.uk"

result = re.match(pattern, text) # Will return a match object if finds anything, "None" otherwise
if result:
    print(result.group())  # some.mail.address@example.co.uk
    print(result.group(1)) # some.mail.address
    print(result.group(2)) # example
    print(result.group(3)) # co.uk
```

You can also name the groups and use them as a dictionary:
(?P<GROUP_NAME>...) is how you name them

> Example of named groups and a regex pattern for email(you don't have to make the pattern a multi-line string)
```python
import re

pattern = r"""
(?P<username>[\w\.]+)@
(?P<domain_name>\w+)\.
(?P<domain_end>[\w\.]+)
"""
text = "some.mail.address@example.co.uk"

result = re.match(pattern, text) # Will return a match object if finds anything, "None" otherwise
if result:                                 
    print(result.group())   # some.mail.address@example.co.uk
    print(result.group(1))  # some.mail.address
    print(result.group("domain_name"))   # example
    print(result.group("domain_end"))    # co.uk
```

