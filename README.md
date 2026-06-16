# Dammie1
Calc
# Simple CLI Calculator

A lightweight, interactive command-line calculator written in Python. It supports basic arithmetic operations and includes robust input validation.

## ✨ Features
* **Core Math Operations:** Addition, Subtraction, Multiplication, and Division.
* **Error Handling:** Gracefully handles division-by-zero errors and invalid non-numeric inputs.
* **Looping Interface:** Keep making calculations without restarting the program until you choose to exit.

## 🚀 Getting Started

### Prerequisites
Make sure you have [Python 3](https://www.python.org/) installed on your machine.

### Installation & Running
1. Clone this repository to your local machine:
   --- Simple Terminal Calculator ---
Select an operation:
1. Add (+)
2. Subtract (-)
3. Multiply (*)
4. Divide (/)
5. Exit

Enter choice (1/2/3/4/5): 1
Enter first number: 10
Enter second number: 5
Result: 10.0 + 5.0 = 15.0
const readline = require('readline');

// Create an interface for reading input from the terminal
const rl = readline.createInterface({
    input: process.stdin,
    output: process.stdout
});

const showMenu = () => {
    console.log("\n--- Simple Terminal Calculator ---");
    console.log("1. Add (+)");
    console.log("2. Subtract (-)");
    console.log("3. Multiply (*)");
    console.log("4. Divide (/)");
    console.log("5. Exit");
    askChoice();
};

const askChoice = () => {
    rl.question("\nEnter choice (1-5): ", (choice) => {
        choice = choice.trim();

        if (choice === '5') {
            console.log("Goodbye!");
            rl.close();
            return;
        }

        if (['1', '2', '3', '4'].includes(choice)) {
            rl.question("Enter first number: ", (input1) => {
                rl.question("Enter second number: ", (input2) => {
                    const num1 = parseFloat(input1);
                    const num2 = parseFloat(input2);

                    // Validate inputs
                    if (isNaN(num1) || !isFinite(num1) || isNaN(num2) || !isFinite(num2)) {
                        console.log("Invalid input! Please enter numbers only.");
                        return showMenu(); // Restart the menu loop
                    }

                    // Perform calculation
                    switch (choice) {
                        case '1':
                            console.log(`Result: ${num1} + ${num2} = ${num1 + num2}`);
                            break;
                        case '2':
                            console.log(`Result: ${num1} - ${num2} = ${num1 - num2}`);
                            break;
                        case '3':
                            console.log(`Result: ${num1} * ${num2} = ${num1 * num2}`);
                            break;
                        case '4':
                            if (num2 === 0) {
                                console.log("Error! Division by zero.");
                            } else {
                                console.log(`Result: ${num1} / ${num2} = ${num1 / num2}`);
                            }
                            break;
                    }
                    showMenu(); // Loop back for another calculation
                });
            });
        } else {
            console.log("Invalid choice. Please select an option between 1 and 5.");
            showMenu();
        }
    });
};

// Start the program
showMenu();
