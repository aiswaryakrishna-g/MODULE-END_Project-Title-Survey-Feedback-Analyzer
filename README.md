[README.md](https://github.com/user-attachments/files/35919162/README.md)
# Survey Feedback Analyzer

**Python Fundamentals – Module End Assignment 4**
Author: Aiswarya Krishna G

A text-based feedback analysis tool built in Python. It stores survey feedback in a dictionary of lists, accepts new entries from the user, cleans the text, counts keywords, and prints summary insights. Built and run in a Jupyter Notebook.

## Problem Statement

Analysing textual feedback is a critical step in data science for extracting insights, improving services and understanding user sentiment. This project applies core Python concepts (dictionaries, lists, loops, conditionals, string operations and user-defined functions) to build a small feedback analysis tool.

## Features

- Preloaded dictionary of 10 survey feedbacks (`S_No`, `Name`, `Feedback`, `Rating`)
- Add any number of new feedbacks through user input, with rating validation (1–5) and auto-incrementing `S_No` from 11
- Text cleaning: punctuation removal, extra-space removal, trimming and lowercasing
- `count_word_in_feedbacks(word)` function for case-insensitive keyword counts
- Summary insights: cleaned data, average rating, longest comment, unique words
- Optional: feedbacks sorted by rating (highest to lowest) using `zip()` and `sorted()`

## Concepts Used

`dict` of `list`s · `input()` and type conversion · `for` and `while` loops · `if` conditions · string methods (`replace`, `split`, `join`, `lower`) · user-defined functions · `set` · `zip()` and `sorted()` with `lambda`

## Project Steps

### Step 1: Preloaded Feedbacks
The program starts with a dictionary of lists holding 10 feedbacks.

```python
feedback_data = {
    'S_No': [1, 2, 3, 4, 5, 6, 7, 8, 9, 10],
    'Name': ['Ravi', 'Meera', 'Sam', 'Anu', 'Raj', 'Divya', 'Arjun', 'Kiran', 'Leela', 'Nisha'],
    'Feedback': [
        ' Very GOOD Service!!!',
        'poor support, not happy ',
        'GREAT experience! will come again.',
        'okay okay...',
        ' not BAD',
        'Excellent care, excellent staff!',
        'good food and good ambience!',
        'Poor response and poor handling of issue',
        'Satisfied. But could be better.',
        'Good support... quick service.'
    ],
    'Rating': [5, 2, 5, 3, 2, 5, 4, 1, 3, 4]
}
```

### Step 2: Add More Feedbacks
The user enters how many feedbacks to add, then a name, feedback text and rating for each. A `while` loop keeps asking until the rating is between 1 and 5. `S_No` is the last serial number plus 1, so new entries start at 11. Each value is appended to its list so all four lists stay aligned.

```python
n = int(input("How many more feedbacks do you want to add? "))
for i in range(n):
    name = input("Enter name: ")
    text = input("Enter feedback: ")
    rating = int(input("Enter rating (1-5): "))
    while rating < 1 or rating > 5:
        print("Rating must be between 1 and 5.")
        rating = int(input("Enter rating (1-5): "))
    next_sno = feedback_data['S_No'][-1] + 1
    feedback_data['S_No'].append(next_sno)
    feedback_data['Name'].append(name)
    feedback_data['Feedback'].append(text)
    feedback_data['Rating'].append(rating)
```

### Step 3: Text Cleaning
Each feedback is cleaned in place: punctuation (`.` `,` `!` `?`) is removed with `.replace()`, `' '.join(text.split())` collapses multiple spaces and trims both ends, and `.lower()` converts to lowercase.

```python
for i in range(len(feedback_data['Feedback'])):
    text = feedback_data['Feedback'][i]
    for p in ['.', ',', '!', '?']:
        text = text.replace(p, '')
    text = ' '.join(text.split())
    text = text.lower()
    feedback_data['Feedback'][i] = text
```

### Step 4: Word Count Insights
`count_word_in_feedbacks(word)` returns how many feedbacks contain the word. It matches whole words using `text.split()`, is case-insensitive, and counts each feedback once even if the word repeats.

```python
def count_word_in_feedbacks(word):
    word = word.lower()
    count = 0
    for text in feedback_data['Feedback']:
        if word in text.split():
            count += 1
    return count

print("Feedbacks containing 'good':", count_word_in_feedbacks('good'))
print("Feedbacks containing 'poor':", count_word_in_feedbacks('poor'))
print("Feedbacks containing 'excellent':", count_word_in_feedbacks('excellent'))
```

### Step 5: Final Summary and Insights
Prints the cleaned dictionary, the average rating, the feedback with the most words, and the unique words (using a `set`, shown alphabetically).

```python
print("Final cleaned feedback_data:")
print(feedback_data)

average_rating = sum(feedback_data['Rating']) / len(feedback_data['Rating'])
print("Average rating:", round(average_rating, 2))

longest_index = 0
max_words = 0
for i in range(len(feedback_data['Feedback'])):
    word_count = len(feedback_data['Feedback'][i].split())
    if word_count > max_words:
        max_words = word_count
        longest_index = i
print("Longest feedback:", feedback_data['Feedback'][longest_index])
print("By:", feedback_data['Name'][longest_index])
print("Word count:", max_words)

unique_words = set()
for text in feedback_data['Feedback']:
    for w in text.split():
        unique_words.add(w)
print("Unique words:", sorted(unique_words))
```

### Optional: Sort by Rating
`zip()` joins rating, name and feedback into rows, and `sorted()` orders them by rating, highest first.

```python
combined = zip(feedback_data['Rating'], feedback_data['Name'], feedback_data['Feedback'])
sorted_entries = sorted(combined, key=lambda x: x[0], reverse=True)
for rating, name, text in sorted_entries:
    print(rating, "-", name, "-", text)
```

## Sample Run

Inputs used: two extra feedbacks (Asha, 5 and Vijay, 2).

```text
How many more feedbacks do you want to add? 2
Enter name: Asha
Enter feedback: Loved the quick service, very helpful staff!
Enter rating (1-5): 5
Enter name: Vijay
Enter feedback: Not good... waiting time was too long!!
Enter rating (1-5): 2
Feedbacks containing 'good': 4
Feedbacks containing 'poor': 2
Feedbacks containing 'excellent': 1
Final cleaned feedback_data:
{'S_No': [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12], 'Name': ['Ravi', 'Meera', 'Sam', 'Anu', 'Raj', 'Divya', 'Arjun', 'Kiran', 'Leela', 'Nisha', 'Asha', 'Vijay'], 'Feedback': ['very good service', 'poor support not happy', 'great experience will come again', 'okay okay', 'not bad', 'excellent care excellent staff', 'good food and good ambience', 'poor response and poor handling of issue', 'satisfied but could be better', 'good support quick service', 'loved the quick service very helpful staff', 'not good waiting time was too long'], 'Rating': [5, 2, 5, 3, 2, 5, 4, 1, 3, 4, 5, 2]}
Average rating: 3.42
Longest feedback: poor response and poor handling of issue
By: Kiran
Word count: 7
Unique words: ['again', 'ambience', 'and', 'bad', 'be', 'better', 'but', 'care', 'come', 'could', 'excellent', 'experience', 'food', 'good', 'great', 'handling', 'happy', 'helpful', 'issue', 'long', 'loved', 'not', 'of', 'okay', 'poor', 'quick', 'response', 'satisfied', 'service', 'staff', 'support', 'the', 'time', 'too', 'very', 'waiting', 'was', 'will']
5 - Ravi - very good service
5 - Sam - great experience will come again
5 - Divya - excellent care excellent staff
5 - Asha - loved the quick service very helpful staff
4 - Arjun - good food and good ambience
4 - Nisha - good support quick service
3 - Anu - okay okay
3 - Leela - satisfied but could be better
2 - Meera - poor support not happy
2 - Raj - not bad
2 - Vijay - not good waiting time was too long
1 - Kiran - poor response and poor handling of issue
```

## Observations

- "good" appears in 4 feedbacks, but one of them is "not good waiting time was too long", a negative comment. Simple keyword counting cannot detect negation, so counts show word frequency, not sentiment.
- The longest feedback is Kiran's: "poor response and poor handling of issue" (7 words).
- With only the 10 preloaded entries, the average rating is 3.4.

## How to Run

1. Open a new Jupyter Notebook.
2. Copy each step into its own cell, in order.
3. Run the cells from top to bottom. Enter the requested values when the input box appears.
4. To start over, re-run from Step 1, which resets the data.

## Author

Aiswarya Krishna G
