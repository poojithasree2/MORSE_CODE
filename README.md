# Morse Code Translator

A simple Python program that converts normal text into Morse Code using a dictionary-based approach.

## Features
- Converts alphabets (A-Z) to Morse code
- Supports numbers (0-9)
- Handles spaces between words using `/`
- Easy and beginner-friendly Python project

## Technologies Used
- Python 3

## How It Works
The program:
1. Takes user input
2. Converts text to uppercase
3. Matches each character with its Morse code equivalent
4. Prints the translated Morse code

## Morse Code Translator Program

```python
morse = {
    'A': '.-', 'B': '-...', 'C': '-.-.',
    'D': '-..', 'E': '.', 'F': '..-.',
    'G': '--.', 'H': '....', 'I': '..',
    'J': '.---', 'K': '-.-', 'L': '.-..',
    'M': '--', 'N': '-.', 'O': '---',
    'P': '.--.', 'Q': '--.-', 'R': '.-.',
    'S': '...', 'T': '-', 'U': '..-',
    'V': '...-', 'W': '.--', 'X': '-..-',
    'Y': '-.--', 'Z': '--..',
    '1': '.----', '2': '..---', '3': '...--',
    '4': '....-', '5': '.....', '6': '-....',
    '7': '--...', '8': '---..', '9': '----.',
    '0': '-----'
}

text = input("Enter text: ").upper()

print("Morse Code:")

for ch in text:
    if ch in morse:
        print(morse[ch], end=' ')
    elif ch == ' ':
        print('/', end=' ')
```

## Example

### Input
```text
HELLO 123
```

### Output
```text
.... . .-.. .-.. --- / .---- ..--- ...--
```

## How to Run

1. Install Python
2. Save the file as `morse_code.py`
3. Run the program:

```bash
python morse_code.py
```

## Future Improvements
- Add Morse-to-text decoding
- Add sound/beep support
- Create GUI version
- Add punctuation support

## Author
Poojitha
