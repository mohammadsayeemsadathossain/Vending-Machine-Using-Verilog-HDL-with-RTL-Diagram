# Vending Machine in Verilog HDL

A **finite state machine (FSM)** for a vending machine that sells a 10 Tk product, written in **Verilog HDL** and synthesised with **Intel Quartus II**. The machine accepts 5 Tk, 10 Tk and 20 Tk coins, releases the product when 10 Tk is reached, and returns change.

## How it works
| Input `cash_in` | Meaning |
|---|---|
| `01` | 5 Tk |
| `10` | 10 Tk |
| `11` | 20 Tk |

- **States:** `state0` (0 Tk / idle) and `state1` (5 Tk inserted).
- **Outputs:** `purchase` (product released) and `cash_return` (change given back).
- **Clocked design:** state changes on the rising clock edge, with a synchronous `reset`.

Example: 5 Tk + 5 Tk → `purchase = 1`. 20 Tk → `purchase = 1` and 10 Tk change.

## Repository contents
- `Vending Machine Using Quartus/vendingMachine.v`: the Verilog source
- `vendingMachine.vwf`: simulation waveform
- Quartus project files and reports (fit, map and timing)

## How to run
1. Open the project folder in **Quartus II**.
2. Compile, then open `vendingMachine.vwf` in the waveform simulator to see `purchase` and `cash_return` for each coin sequence.
3. Use **Tools → Netlist Viewers → RTL Viewer** to see the synthesised circuit.

## Skills
Verilog HDL · FSM design · Digital logic · Quartus II synthesis and simulation · RTL analysis

## Author
**Mohammad Sayeem Sadat Hossain** · MSc Artificial Intelligence, University of Jyväskylä · [GitHub](https://github.com/mohammadsayeemsadathossain)
