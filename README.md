
## AIM:
To implement the Word Count program using the MapReduce programming model and determine the frequency of each word in the given input text.

## DESIGN STEPS:

### Step 1:
Clone the repository from GitHub.

### Step 2:
Create a Python/Java project in the preferred IDE (Eclipse/IntelliJ IDEA/VS Code).

### Step 3:
Create the Python/Java program for the Word Count application using the MapReduce concept.

### Step 4:
Implement the **Mapper** phase to read the input text and emit each word as a key with a value.

### Step 5:
Implement the **Shuffle and Sort** phase to group identical words together.

### Step 6:
Implement the **Reducer** phase to sum the values associated with each word and calculate its total frequency.

### Step 7:
Compile and execute the program.

### Step 8:
Verify and display the word frequencies.

## PROGRAM:
```python
from collections import defaultdict
print("="*20)
text = input("Enter the text here: ")
print("="*20)

def mapper(text):
  mapped = []
  words = text.lower().split()
  for word in words:
    mapped.append((word, 1))
  return mapped

def reducer(mapped_data):
  result = defaultdict(int)
  for key, value in mapped_data:
    result[key] += value
  return result

mapped = mapper(text)
reduced = reducer(mapped)

print("="*20)
print("Mapped Output:")
print("-"*20)
for item in mapped:
  print(item)
print("="*20)
print("Word Frequencies:")
print("-"*20)
for word in sorted(reduced):
  print(f"{word} : {reduced[word]}")
print("="*20)
```
## OUTPUT:
<img width="993" height="435" alt="image" src="https://github.com/user-attachments/assets/1280dadf-8e0a-43d1-9ed0-379fed9dcc94" />


## RESULT:

The Word Count program using the MapReduce programming model was implemented successfully, and the frequency of each word in the given input text was computed correctly.
