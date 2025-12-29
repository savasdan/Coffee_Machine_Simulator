# ☕ Coffee Machine Simulator (Python)

A console-based **Coffee Machine Simulator** written in Python.  
The program allows users to order coffee, process coin payments, manage resources, and display reports — simulating the logic of a real coffee machine.

---

## 📌 How the Program Works

1. A menu of available drinks is displayed:
   - Espresso
   - Latte
   - Cappuccino
2. The user selects a drink.
3. The machine checks if enough resources are available.
4. The user inserts coins.
5. If payment is sufficient:
   - Resources are deducted
   - Profit is updated
   - The drink is served
6. Special commands:
   - `report` → displays remaining resources and profit
   - `off` → turns off the machine

---

## 🧠 Features

- Resource management (water, milk, coffee)
- Coin-based payment system
- Change calculation
- Profit tracking
- Tabular menu display using PrettyTable
- Continuous operation loop until turned off

---

## 📂 Project Structure

```
coffee-machine/
│
├── main.py        # Coffee machine logic
└── README.md
```

---

## 🛠️ Technologies Used

- Python 3
- prettytable module

---

## ▶️ How to Run the Program

1. Make sure **Python 3** is installed.
2. Install required dependency:
   ```bash
   pip install prettytable
   ```
3. Run the program:
   ```bash
   python main.py
   ```
4. Follow the on-screen prompts to order coffee.

---

## 🎮 User Commands

- `espresso` / `latte` / `cappuccino` → Order a drink
- `report` → Show available resources and profit
- `off` → Turn off the machine

---

## 🧪 Example Interaction

```
What would you like? (espresso/latte/cappuccino):
latte
Please insert coins.
How many quarters?: 10
Here is your $0.0 in change.
Here is your latte. Enjoy!
```

---

## 🎯 Purpose of the Project

This project was created to:
- Practice Python functions and loops
- Work with dictionaries and nested data structures
- Simulate real-world logic using code
- Handle user input and validation

---

## 🚀 Possible Improvements

- Add refill functionality
- Handle invalid drink selections
- Support additional drinks
- Convert to OOP-based design
- Add unit tests
