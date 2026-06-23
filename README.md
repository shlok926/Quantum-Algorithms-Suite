# Quantum Computing Algorithms Suite

## Project Overview
This repository contains a comprehensive suite of Jupyter Notebooks demonstrating foundational and advanced quantum computing algorithms. The labs showcase everything from basic quantum operations to complex algorithms like Shor's, Grover's, and Quantum Machine Learning. Each algorithm is implemented using Qiskit and designed to serve as both an educational resource and a practical demonstration of quantum computational advantages.

## Algorithms Covered
1. **[Bernstein-Vazirani Algorithm](01-Bernstein-Vazirani/)**: Demonstrates how a quantum computer can find a hidden string in a single query.
2. **[Simon's Algorithm](02-Simons-Algorithm/)**: Shows an exponential speedup in finding the period of a 2-to-1 function.
3. **[Grover's Search (2-Qubit)](03-Grovers-Search-2Qubit/)**: An introduction to amplitude amplification, searching an unstructured database of 4 items.
4. **[Grover's Search (3-Qubit)](04-Grovers-Search-3Qubit/)**: A scaled-up version of Grover's algorithm searching 8 items.
5. **[Quantum Fourier Transform (QFT)](05-Quantum-Fourier-Transform/)**: The quantum analogue of the discrete Fourier transform, a crucial subroutine for many quantum algorithms.
6. **[Shor's Algorithm](06-Shors-Algorithm/)**: Implements period finding to demonstrate the algorithm capable of factoring integers in polynomial time.
7. **[Quantum Support Vector Machine (QSVM)](07-QSVM-Classifier/)**: A quantum machine learning application that uses a quantum kernel to classify data.
8. **[BB84 Quantum Key Distribution (QKD)](08-BB84-QKD/)**: A cryptographic protocol utilizing quantum mechanics to guarantee secure communication.

## Technologies Used
- **Python 3.x**: Primary programming language.
- **Qiskit**: IBM's open-source SDK for working with quantum computers at the level of pulses, circuits, and application modules.
- **Qiskit Aer**: High-performance quantum computing simulators with realistic noise models.
- **Qiskit Machine Learning**: For the QSVM classifier.
- **Jupyter Notebooks**: Interactive computational environment used to run the labs.
- **NumPy & Pandas**: For data manipulation and scientific computing.
- **Matplotlib**: For visualization of quantum states and circuits.

## Installation Steps
1. **Clone the repository:**
   ```bash
   git clone <repository_url>
   cd Quantum-Computing-Algorithms-Suite
   ```

2. **Create a virtual environment (Optional but recommended):**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install the required dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

## Usage Instructions
1. Navigate to the root directory of the project.
2. Launch Jupyter Notebook or Jupyter Lab:
   ```bash
   jupyter notebook
   ```
3. Open the desired lab directory (e.g., `01-Bernstein-Vazirani/`) and click on the `.ipynb` file.
4. Execute the cells sequentially to understand the theory, see the quantum circuit construction, and observe the simulated or actual hardware results.

## Learning Outcomes
By exploring this suite, users will:
- Gain hands-on experience constructing quantum circuits using Qiskit.
- Understand the mathematical theory behind key quantum algorithms.
- Learn how quantum amplitude amplification and phase estimation provide speedups over classical algorithms.
- See practical applications of quantum computing in cryptography (BB84) and machine learning (QSVM).
- Learn to interpret quantum state visualizations and measurement probability histograms.
