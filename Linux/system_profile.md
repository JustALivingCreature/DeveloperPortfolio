# Workstation System Profile

## Hardware & OS Specifications

| Component | Specification |
| :--- | :--- |
| **CPU Model & Cores** | Intel(R) Core(TM) i5-7200U CPU @ 2.50GHz (2 Physical Cores, 4 Logical Processors) |
| **Total & Available RAM** | 8.00 GB Installed Physical RAM (7.88 GB Usable; ~3.8 GiB WSL2 VM Allocation) |
| **Primary Storage** | 477 GB SSD (Model: EVMM2/512GB) |
| **Operating System & Kernel** | Ubuntu on WSL2 (Linux 6.18.58.1-microsoft-standard-WSL2) |

---

## Binary Number Representation

### 1. Decimal `75` to Binary (Repeated Division by 2)

* $75 \div 2 = 37$ remainder **$1$** (LSB)
* $37 \div 2 = 18$ remainder **$1$**
* $18 \div 2 = 9$ remainder **$0$**
* $9 \div 2 = 4$ remainder **$1$**
* $4 \div 2 = 2$ remainder **$0$**
* $2 \div 2 = 1$ remainder **$0$**
* $1 \div 2 = 0$ remainder **$1$** (MSB)

Reading the remainders from bottom (MSB) to top (LSB):
**$75_{10} = 1001011_2$**

### 2. Binary `110101` to Decimal (Positional Weight Method)

$$110101_2 = (1 \times 2^5) + (1 \times 2^4) + (0 \times 2^3) + (1 \times 2^2) + (0 \times 2^1) + (1 \times 2^0)$$

$$= (1 \times 32) + (1 \times 16) + (0 \times 8) + (1 \times 4) + (0 \times 2) + (1 \times 1)$$

$$= 32 + 16 + 0 + 4 + 0 + 1 = \mathbf{53_{10}}$$

### 3. Why Computers Use Binary Internally

Computers use binary internally because digital electronic circuits rely on millions of microscopic transistors that reliably represent two discrete voltage states—**ON (1)** and **OFF (0)**—providing maximum noise immunity and hardware simplicity.
