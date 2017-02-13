# Overview
Be a psychic and guess what number the computer is thinking!

Extracts routine to a function to reuse code. Convey the practicality and advantages of reusing code, clarity of modularity. This is the guessing game where players must guess a randomly chosen number (1-100). They get 7 guesses to find the number. Players are asked to guess a number and then are told whether the number is higher or lower than the real number. Initially we don't tell them how many guesses it will take and we will ask them to guess.

# New Concepts
### Loops:
By now, you should have already had a bit of experience writing loops. 

In python, there exists two types of loops:
* for
* while

Examples of each are shown below:

```python
    pizza = ["cheese", "pepperoni", "sausage", "pineapple", "ham"]

    for topping in pizza:
        print(topping)

    count = 0
    while count < len(pizza):
        print(pizza[count])
        count = count + 1
```
When you run these loops, you will notice that we get the exact same output. A **for** loop is used to repeat whatever code is within in a certain number of times. A **while** loop is used when we need to run the code within it until a particular condition occurs. However, a **while** loop can do whatever a **for** loop can but not vice-versa. The advantage of using a **for** loop is that it is much more simple to read and write.

```python
for item in ["a","b","c"]:
    print(item)

for num in [0,1,2]:
    print(num*2)

for num in range(5):
    print(num)

aString = "hello"
for c in foo:
    print(c)
```

### Functions:

# Let's Get Started

# Sample Output

# Stretch Goals
##Game of Pig
* **Rules**: Two players race to reach 100 points. Each turn, a player repeatedly rolls a die until either a 1 is rolled or the player holds and scores the sum of the rolls (i.e. the turn total). At any time during a player's turn, the player is faced with two decisions:

    * **roll** - If the player rolls a
        * **1**: the player scores nothing and it becomes the opponent's turn.
        * **2-6**: the number is added to the player's turn total and the player's turn continues.
    * **hold** - The turn total is added to the player's score and it becomes the opponent's turn.