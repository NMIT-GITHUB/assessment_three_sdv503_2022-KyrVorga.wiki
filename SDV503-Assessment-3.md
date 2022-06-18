# Functional Requirements

Must take two inputs from the user, numbers only.
Must have 6 math operators: Addition, subtraction, division, multiplication, power and remainder.
Each operator must return the result and have a different colour scheme.

## How will the user choose an operator to use?

1. the user could type the equation e.g., 13 * 5 or 9^3. The program can try to identify the characters and then choose a method based on that.
2. The program could output all of the operators..
3. the user is given a list of options at the beginning, they can then use numbers to input their choice, the program would likely repeat until closed with a certain input.

option 3 is the most suitable for this project.

## Input Validation

The program must prevent the user from entering anything other than a valid input.
valid inputs are integers for multi-choice selections and doubles for math inputs
must reject strings, arrays, null and empty.

