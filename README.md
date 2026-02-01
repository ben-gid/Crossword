# Crossword Puzzle Generator

A constraint satisfaction problem (CSP) solver that generates crossword puzzles using backtracking search with arc consistency. This project was developed as part of CS50's Introduction to Artificial Intelligence with Python coursework.

## Overview

This program uses AI techniques to automatically generate crossword puzzles given:
1. A **structure file** defining the puzzle grid layout
2. A **word list** providing the vocabulary to fill the puzzle

The solver treats crossword generation as a constraint satisfaction problem where each word position (variable) must be assigned a word (value) that satisfies both unary constraints (word length) and binary constraints (character overlap with neighboring words).

## Features

- **Node Consistency**: Ensures each variable's domain contains only words of the correct length
- **Arc Consistency (AC-3)**: Enforces binary constraints between overlapping variables
- **Backtracking Search**: Systematically explores possible assignments to find a solution
- **Smart Heuristics**:
  - **Minimum Remaining Values (MRV)**: Selects variables with the fewest legal values first
  - **Degree Heuristic**: Breaks ties by choosing variables with the most neighbors
  - **Least Constraining Value**: Orders domain values to minimize impact on neighbors
- **Visual Output**: Generates both terminal and PNG image representations of solved puzzles

## Problem Formulation

### Variables
Each variable represents a sequence of squares in the crossword grid, defined by:
- Row position (`i`)
- Column position (`j`)
- Direction (`ACROSS` or `DOWN`)
- Length (number of letters)

### Constraints

**Unary Constraints:**
- Each word must have exactly the length required by its variable

**Binary Constraints:**
- Overlapping variables must have matching characters at their intersection points
- All words in the puzzle must be unique (no duplicates)

### Example
For a simple crossword structure, Variable 1 (across, length 4) and Variable 2 (down, length 4) might overlap at position (1, 0), meaning the second letter of Variable 1 must match the first letter of Variable 2.

## Installation

### Requirements
- Python 3.x
- Pillow (for image generation)

### Setup
```bash
# Clone or download the repository
cd crossword

# Install required dependencies
pip3 install Pillow
```

## Usage

### Basic Command
```bash
python generate.py <structure_file> <words_file> [output_image]
```

### Parameters
- `structure_file`: Path to the puzzle structure file (e.g., `data/structure1.txt`)
- `words_file`: Path to the word list file (e.g., `data/words1.txt`)
- `output_image` (optional): Path to save the puzzle as a PNG image

### Example Commands
```bash
# Generate puzzle and print to terminal
python generate.py data/structure1.txt data/words1.txt

# Generate puzzle and save as image
python generate.py data/structure1.txt data/words1.txt output.png
```

## File Structure

```
crossword/
├── crossword.py          # Variable and Crossword classes (provided)
├── generate.py           # CrosswordCreator class with CSP solver
├── assets/               # Font files for image generation
│   └── fonts/
│       └── OpenSans-Regular.ttf
├── data/                 # Example structure and word files
│   ├── structure0.txt
│   ├── structure1.txt
│   ├── structure2.txt
│   ├── words0.txt
│   ├── words1.txt
│   └── words2.txt
└── README.md
```

### Creating Custom Puzzles

**Structure File Format:**
- Use `_` to represent fillable squares
- Use any other character (e.g., `#`, space) for blocked squares
- Example:
```
___#___
___#___
_______
#___#__
#___#__
```

**Word List Format:**
- One word per line
- Words should be in uppercase or will be converted automatically
- Example:
```
CAT
DOG
BIRD
FISH
```

## Implementation Details

### Core Algorithm

The solution implements the following CSP techniques:

1. **`enforce_node_consistency()`**
   - Removes words from variable domains that don't match the required length

2. **`revise(x, y)`**
   - Makes variable `x` arc-consistent with variable `y`
   - Removes values from `x`'s domain that have no valid corresponding value in `y`'s domain

3. **`ac3(arcs=None)`**
   - Implements the AC-3 algorithm for enforcing arc consistency
   - Processes a queue of arcs, revising domains and adding new arcs as needed
   - Returns `False` if any domain becomes empty (unsolvable)

4. **`assignment_complete(assignment)`**
   - Checks if all variables have been assigned values

5. **`consistent(assignment)`**
   - Validates that an assignment satisfies all constraints:
     - All values are distinct
     - All values have the correct length
     - No conflicts at overlapping positions

6. **`order_domain_values(var, assignment)`**
   - Returns domain values sorted by the least-constraining-values heuristic
   - Prioritizes values that eliminate fewer options for neighboring variables

7. **`select_unassigned_variable(assignment)`**
   - Chooses the next variable to assign using:
     - MRV: Variable with the fewest remaining values
     - Degree heuristic: Variable with the most unassigned neighbors (tiebreaker)

8. **`backtrack(assignment)`**
   - Recursive backtracking search with constraint propagation
   - Returns a complete valid assignment or `None` if unsolvable

### Algorithm Optimization

The implementation uses several optimizations:
- **Inference**: Arc consistency maintained during search (optional)
- **Variable ordering**: MRV + Degree heuristic reduces search space
- **Value ordering**: Least-constraining value reduces backtracking

## Example Output

### Terminal Output
```
crossword main ?  ❯ python generate.py data/structure0.txt data/words0.txt 
(x,y): (Variable(4, 1, 'across', 4), Variable(0, 1, 'down', 5))
(x,y): (Variable(1, 4, 'down', 4), Variable(4, 1, 'across', 4))
(x,y): (Variable(4, 1, 'across', 4), Variable(0, 1, 'across', 3))
(x,y): (Variable(4, 1, 'across', 4), Variable(1, 4, 'down', 4))
(x,y): (Variable(0, 1, 'down', 5), Variable(4, 1, 'across', 4))
(x,y): (Variable(0, 1, 'across', 3), Variable(0, 1, 'down', 5))
(x,y): (Variable(0, 1, 'down', 5), Variable(0, 1, 'across', 3))
(x,y): (Variable(0, 1, 'down', 5), Variable(1, 4, 'down', 4))
(x,y): (Variable(0, 1, 'across', 3), Variable(4, 1, 'across', 4))
(x,y): (Variable(0, 1, 'across', 3), Variable(0, 1, 'down', 5))
(x,y): (Variable(0, 1, 'across', 3), Variable(1, 4, 'down', 4))
(x,y): (Variable(1, 4, 'down', 4), Variable(4, 1, 'across', 4))
(x,y): (Variable(1, 4, 'down', 4), Variable(0, 1, 'down', 5))
(x,y): (Variable(1, 4, 'down', 4), Variable(0, 1, 'across', 3))
█SIX█
█E██F
█V██I
█E██V
█NINE
```

### PNG Output
The solver can also generate a visual representation with black squares for blocks and white squares with letters for the solution.

## Technical Concepts

### Constraint Satisfaction Problems (CSP)
A CSP consists of:
- **Variables**: Things that need values
- **Domains**: Possible values for each variable
- **Constraints**: Rules that limit which combinations of values are valid

### Arc Consistency
A variable `X` is arc-consistent with variable `Y` if for every value in `X`'s domain, there exists a value in `Y`'s domain that satisfies the constraint between them.

### Backtracking Search
A depth-first search algorithm that:
1. Assigns values to variables one at a time
2. Checks consistency after each assignment
3. Backtracks when an inconsistency is found
4. Returns when a complete consistent assignment is found

## Credits

- **Course**: CS50's Introduction to Artificial Intelligence with Python
- **Institution**: Harvard University
- **Source**: [CS50 AI 2023](https://cs50.harvard.edu/ai/)
- **Original Prompt**: See `promt.txt` for full project specification or [link](https://cs50.harvard.edu/ai/projects/3/crossword/)

## License

This project was created for educational purposes as part of CS50AI coursework.
