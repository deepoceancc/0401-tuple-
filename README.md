# 0401-tuple-
map()
What this line does:
n = int(input())
input() reads a line of text from the user.
Example: if you type 3 and press Enter, input() returns the string "3"
int(...) converts that string into an integer → 3
That integer is stored in n
What n actually represents
n is NOT the number of characters you typed.
n is the “number of elements the user will enter on the next line”.
Example:
Input line 1: 3   <- this tells the program "there will be 3 numbers next"
Input line 2: 10 20 30
Step 1: n = int(input()) → n = 3 (meaning 3 numbers will follow)
Step 2: integer_tuple = tuple(map(int, input().split())) → reads 10 20 30 and makes (10, 20, 30)
So even though you typed only one character “3”, it’s a signal to the program: “there will be 3 numbers in the next input line.”
Analogy
Think of it like a ticket at the store:
You tell the cashier: “I have 3 items.” (n = 3)
Then you give the items: 10, 20, 30 (the numbers themselves)
The first number isn’t counted itself — it just tells the program how many items to expect.
✅ Key point:
n = int(input()) → converts the first line into an integer
That integer tells Python how many numbers to read next, not how many characters you typed.
