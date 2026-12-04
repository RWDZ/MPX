# X-Precision: Arbitrary-Precision Mathematics for HP Prime

[![Precision](https://img.shields.io/badge/Precision-Arbitrary-blue.svg)](#6-internal-number-representation-list-format)
[![Platform](https://img.shields.io/badge/Platform-HP%20Prime-green.svg)](#)
[![License](https://img.shields.io/badge/License-MIT-orange.svg)](#)

**X-Precision** is a powerful arbitrary-precision computing environment designed specifically for the HP Prime. It enables full mathematical operations with arbitrary-precision floating-point numbers, far exceeding the standard capabilities of the device.

## 🚀 Key Features

*   **Intelligent Interpreter:** Write complex mathematical expressions directly as strings, similar to a full-featured programming language.
*   **Cryptographic Arsenal:** Built-in tools for primality testing, modular inversion, and root extraction.
*   **Data Processing:** Instant conversion between text (UTF-8/16), hexadecimal codes, and high-precision numbers.
*   **High-Precision Control:** Manage precision dynamically to perform calculations with hundreds or even thousands of digits.

---

## 🛠 Quick Start

### 1. Setting Precision
Before performing calculations, you must set the desired precision using `xe_setp(p)`.
> **Note:** The number of digits (total and decimal places) is approximately $p \times 6$. To guarantee $N$ digits, use `p = ceil(N/6) + 1`.

### 2. Using the Interpreter
The easiest way to use X-Precision is through the built-in expression interpreter.

| Command | Return Type | Description |
| :--- | :--- | :--- |
| `xes("expr")` | **String** | Returns a beautifully formatted string of the result. |
| `xet("expr", k)` | **Delimited String** | Returns a string with delimiters every $k$ characters. |
| `xev("expr")` | **Scalar** | Returns a numeric value for use in further mathematical operations. |

**Examples:**
```javascript
xe_setp(10)
xes("2 + 3 * 4")             // Result: "14"
xes("sqrt(2)")               // Result: "1.414213562373095048801688724209698078569671875376948073176679"
xet("1234567 / 7", 3)        // Result: "176 366.714 285 714 285 714 285 714 285 714 285 714 285 714 285 714 285 714 285"
xev("sqrt(9)") * 2           // Result: 6 (scalar)
```

---

## 📚 Function Reference

### 🔢 Arithmetic & Advanced Math
*   **Basic:** `abs(x)`, `exp(x)`, `ln(x)`, `sqrt(x)`, `pow(x, y)`, `factorial(x)`
*   **Trigonometry:** `sin(x)`, `cos(x)`, `tan(x)`, `asin(x)`, `acos(x)`, `atan(x)`
*   **Number Theory:**
    *   `prime(f, a)`: Miller–Rabin primality test.
    *   `gcd(a, b)` / `extgcd(a, b)`: Greatest common divisor and Bézout coefficients.
    *   `modinv(a, m)`: Modular inverse.
    *   `sqmod(f, m)`: Square root modulo a prime (Tonelli–Shanks).
    *   `powermod(f, m, g)`: Calculates $f^m \pmod g$.

### 🔄 Data Conversion
*   **Hexadecimal:** `ha(s)` (Little-endian), `hb(s)` (Big-endian), `hc(s)` (C++ style).
*   **Text:** `xita(s)` (UTF-16), `xitb(s)` (UTF-8), `xota(f)`, `xotb(f)`.
*   **Rational:** `cont(f, r, p)`: Converts a number to a rational fraction $x/y$ with error $r$.

### ⚙️ Flow Control & Logic
The interpreter supports logical operations and loops:
*   **Logic:** `and`, `or`, `xor`, `not`, `if(condition, true_val, false_val)`
*   **Loops:** `for(variable, start, stop, action)`
*   **Equation Solving:** `solve(x, f0, f1, func)` finds the root of the equation.

---

## 💻 For Programmers (Direct API Usage)

If you are writing complex scripts, avoid string parsing and call the functions directly. You must first convert your data into the **X-Precision format**.

### Data Conversion Helpers
| Function | Description |
| :--- | :--- |
| `xiv(v)` | Convert scalar/string to X-Precision number. |
| `xis(s)` | Convert string to X-Precision number. |
| `xim(f)` | Convert `{exponent, mantissa}` list to X-Precision. |
| `xov(f)` | Convert X-Precision to scalar value. |
| `xos(f)` | Convert X-Precision to string. |
| `xom(f)` | Convert to normalized `{exponent, mantissa}` pair. |

**Example Call Template:**
`Result = Function( xiv(num1), xiv(num2) )`

---

## 📦 Internal Number Representation

X-Precision uses a specific list format to represent numbers:
`{exponent, mantissa}`

*   **Positive number:**
    *   `{0, 123456, 789012}` $\rightarrow 123456.789012$
    *   `{-3, 123456, 789012}` $\rightarrow 0.000000123456789012$
*   **Negative number:** If the first element (exponent) is fractional.
    *   `{-1.1,1234,78,90123}` $\rightarrow -1234.000078090123$
*   **Zero:** `{0}` or `{X, 0}`.

**Maximum representable value:** 10<sup>1000000</sup>.

---

## 📝 Examples

### 1. High-Precision $\exp(\pi \cdot \sqrt{163})$
This demonstrates the incredible precision capability:
```javascript
// In a Program (ProgA)
xe_setp(7)
xet("exp(pi*sqrt(163))",6)
// Result: "262537 412640 768743.999999 999999 250070 842973"
```

### 2. Using Variables and Loops
```javascript
// Assigning and calculating in one string
xes("x1=0; for(x2, 1, 3, x1=x1+x2); x1")
// Result: "6"
```
