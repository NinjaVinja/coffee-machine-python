# ☕ Coffee Machine Simulator (Python)

A simple command-line Coffee Machine Simulator built with Python. This project simulates the basic functionality of a coffee vending machine where users can order drinks, insert coins, and receive change while the machine manages available resources.

---

## 📌 Features

- Order three different drinks:
  - Espresso
  - Latte
  - Cappuccino
- Checks if enough ingredients are available.
- Coin payment system.
- Calculates and returns change.
- Tracks machine profit.
- Displays current resources using the `report` command.
- Turns off the machine using the `off` command.

---

## 🛠️ Technologies Used

- Python 3
- Dictionaries
- Functions
- Loops
- Conditional Statements
- Global Variables

---

## 📂 Project Structure

```
coffee-machine-python/
│
├── main.py
└── README.md
```

---

## 🚀 How to Run

1. Clone this repository.

```bash
git clone https://github.com/your-username/coffee-machine-python.git
```

2. Open the project folder.

```bash
cd coffee-machine-python
```

3. Run the program.

```bash
python main.py
```

---

## ☕ Available Drinks

| Drink | Cost |
|--------|------|
| Espresso | $1.50 |
| Latte | $2.50 |
| Cappuccino | $3.00 |

---

## 💰 Coin Values

The machine accepts:

- Quarter = $0.25
- Dime = $0.10
- Nickel = $0.05
- Penny = $0.01

---

## 🖥️ Example

```
What would you like? (espresso/latte/cappuccino): latte

Please insert coins.

how many quarters?: 10
how many dimes?: 0
how many nickles?: 0
how many pennies?: 0

Here is $0.0 in change.
Here is your latte ☕️. Enjoy!
```

---

## 📊 Report Command

Typing:

```
report
```

Displays:

```
Water: 300ml
Milk: 200ml
Coffee: 100g
Money: $0
```

---

## 🔄 Workflow

1. User selects a drink.
2. Machine checks available ingredients.
3. User inserts coins.
4. Machine verifies payment.
5. Change is returned (if applicable).
6. Resources are deducted.
7. Drink is served.

---

## 📚 Concepts Practiced

- Functions
- Dictionaries
- Nested Dictionaries
- Loops
- Conditional Logic
- Resource Management
- Input/Output
- Basic State Management

---

## 🎯 Learning Objectives

This project helps beginners practice:

- Breaking problems into functions
- Working with nested dictionaries
- Simulating real-world systems
- Managing program state
- Building interactive command-line applications

---

## 👨‍💻 Author

**Muhammad Taha Ahmad**

BS Computer Science Student

---

## ⭐ License

This project is created for learning and educational purposes.
---

## 🤝 Connect with Me

- 💼 LinkedIn: [https://www.linkedin.com/in/muhammad-taha-ahmad-391679262/]

---
