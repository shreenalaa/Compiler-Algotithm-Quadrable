
# 🧮 Quadruple Generator GUI (Python + Tkinter)

A simple Python GUI application for generating **quadruples (intermediate code representation)** using Tkinter and Pandas.
This project allows users to input arithmetic/logical operations and automatically generates quadruples with temporary variables, displayed in a dynamic table.

---

## 📌 Features

* 🎯 Generate quadruples in the form:
  **(Operator, Operand1, Operand2, Result)**
* 🧠 Automatic temporary variable generation (T0, T1, T2, ...)
* 🖥️ Interactive GUI using **Tkinter**
* 📊 Table display using **ttk.Treeview**
* 🎨 Styled UI with animations and custom colors
* 📁 Data handling using **Pandas DataFrame**

---

## 🧱 Project Structure

```
quadruple-generator/
│
├── main.py
└── README.md
```

---

## ⚙️ Requirements

Make sure you have Python installed, then install dependencies:

```bash
pip install pandas
```

Tkinter comes pre-installed with Python.

---

## ▶️ How to Run

```bash
python main.py
```

---

## 🧩 How It Works

### 1. Quadruple Class

Represents one intermediate code instruction:

```
(operator, operand1, operand2, result)
```

### 2. QuadrupleGenerator Class

* Manages quadruple list
* Generates temporary variables (T0, T1, T2...)
* Stores quadruples
* Converts them to Pandas DataFrame

### 3. QuadrupleApp (GUI)

* Tkinter-based interface
* Inputs:

  * Operator
  * Operand1
  * Operand2
* Button to generate quadruple
* Table view to display results
* Animated refresh effect

---

## 📸 Example Output

| Operator | Operand1 | Operand2 | Result |
| -------- | -------- | -------- | ------ |
| +        | a        | b        | T0     |
| *        | T0       | c        | T1     |

---

## 🎯 Use Cases

* Compiler Design projects
* Intermediate code generation
* Educational tools for:

  * Compilers
  * Programming Languages
  * Code Optimization
* Teaching compiler concepts visually

---

## 🚀 Future Improvements

* Expression parsing (e.g: `a + b * c`)
* Automatic expression-to-quadruple conversion
* Export to CSV / Excel
* Three-address code generation
* Syntax tree visualization
* Save/load sessions
* Dark mode UI

---

## 👩‍💻 Author

**Shereen Alaa**
Machine Learning Engineer
AI & Educational Software Developer

---

## 📄 License

This project is open-source and available for educational and academic use.

