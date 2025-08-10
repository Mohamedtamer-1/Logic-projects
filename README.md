# 🔢 Four Operations Digital Circuit

## 📌 Overview
This project implements a **4-bit digital circuit** capable of performing four distinct operations on two binary inputs:
1. **4-bit Addition**
2. **OR operation**
3. **AND operation**
4. **Bitwise Inversion** of one input  

The selection of the operation is controlled by a **multiplexer**, enabling only one operation’s result to appear at the output at a time.  
The project was designed and simulated as part of **ECE 121 Project 1**.

---

## 🔍 Features
- 4-bit binary **adder** using cascaded full adders.
- **Bitwise AND** logic between two 4-bit inputs.
- **Bitwise OR** logic between two 4-bit inputs.
- **NOT gate** inversion of all bits in an input.
- **Multiplexer** for selecting the desired operation.
- Modular design using half adders, full adders, and basic logic gates.

---

## 🧠 Learning Objectives
- Understand the design and implementation of **half adders** and **full adders**.
- Learn how to cascade full adders to create a **4-bit adder**.
- Apply **basic logic gates** (AND, OR, NOT) to multi-bit inputs.
- Implement **multiplexers** for function selection.
- Integrate multiple logic functions into a single, configurable circuit.

---

## ⚙️ Hardware Components (Logic Elements)
- **Half Adder**
- **Full Adder**
- **4-bit Adder** (4 × Full Adder)
- **AND Gates**
- **OR Gates**
- **NOT Gates**
- **4-to-1 Multiplexer** (for output selection)
- Wires & Splitters for 4-bit signals

---

## 💻 Software / Simulation Tools
- **Logisim** (or equivalent digital logic simulator)
- Prebuilt logic circuit files (`.circ`)

---

## ▶️ Run Instructions

### Hardware/Simulation Setup
1. Open the provided `.circ` file in **Logisim**.
2. Verify the following input connections:
   - **Input A**: 4-bit binary number.
   - **Input B**: 4-bit binary number.
   - **Select Lines** (`S0`, `S1`) for multiplexer control.
3. Each select line combination chooses an operation:
   - `(0,0)` → **4-bit Addition**
   - `(1,0)` → **NOT (Inversion)** of input A
   - `(0,1)` → **AND** between A and B
   - `(1,1)` → **OR** between A and B
4. Observe the output on the 4-bit output display.

---

## 📊 Example Output
**Example with A = 1010 and B = 0110**:
- `(0,0)` → ADD: 1010 + 0110 = **0000** (with carry)
- `(1,0)` → NOT A: 1010 → **0101**
- `(0,1)` → AND: 1010 & 0110 = **0010**
- `(1,1)` → OR: 1010 | 0110 = **1110**

---

## 📈 Results & Discussion
- The 4-bit adder correctly sums binary inputs, carrying over between bits.
- AND and OR gates perform bitwise logic as expected.
- Inversion operation works independently on each bit of input A.
- The **multiplexer** ensures only one operation result is displayed at a time.
- Simulation confirms the correctness of all truth tables and K-map implementations.

---

## 🔮 Future Improvements
- Add **subtraction** capability using 2’s complement logic.
- Expand to **8-bit inputs** for larger data operations.
- Implement a **7-segment display** for decimal output.
- Integrate with programmable control for dynamic input changes.

---

## 📚 References
- Digital Logic Design Lecture Notes, ECE 121.
- Logisim User Guide.
