# NAME - Rohan Yadav | ROLL NO - 2401410035
# COURSE - BTECH CSE CYBER SECURITY | SEMESTER - 5

# OS Resource Manager — Operating System Algorithm Simulator

An interactive command-line **Operating System Resource Manager** developed using **Python and Bash**. This project simulates and demonstrates the fundamental resource management mechanisms used by operating systems, including CPU scheduling, contiguous memory allocation, deadlock handling, and disk scheduling.

The application implements multiple operating system algorithms, evaluates their performance, generates comparison reports, produces visualizations, and maintains execution logs. Python handles the core algorithm implementations and performance analysis, while Bash automates environment setup, dependency management, application execution, and testing.

---

## Key Features

### 1. CPU Scheduling and Process Management

Demonstrates how an operating system allocates CPU time among multiple processes using different scheduling strategies.

**Supported Scheduling Algorithms:**

- **FCFS (First Come First Served):** Executes processes in the order of their arrival.
- **SJF (Shortest Job First):** Selects the process with the shortest burst time using non-preemptive scheduling.
- **SRTF (Shortest Remaining Time First):** Preemptive version of SJF that selects the process with the shortest remaining execution time.
- **Priority Scheduling:** Allocates CPU resources according to process priority using preemptive scheduling.
- **Round Robin (RR):** Allocates CPU time to processes in fixed time slices using a configurable time quantum.

**Performance Analysis:**

- Completion Time (CT)
- Turnaround Time (TAT)
- Waiting Time (WT)
- Response Time (RT)
- Average Waiting Time
- Average Turnaround Time
- Average Response Time

**Visualization:**

- Gantt chart representation of CPU execution.
- Process execution timeline.
- CPU idle-time representation.
- Comparative performance charts.

### 2. Memory Management and Allocation

Simulates contiguous memory allocation techniques used by operating systems to assign available memory blocks to processes.

**Supported Memory Allocation Algorithms:**

- **First Fit:** Allocates the first available memory block that can accommodate the process.
- **Best Fit:** Allocates the smallest available block that can satisfy the process's memory requirement.
- **Worst Fit:** Allocates the largest available memory block to the process.

**Features:**

- Dynamic memory block allocation.
- Memory block splitting after allocation.
- Reuse of remaining free memory.
- Allocation status and memory utilization analysis.
- Comparison of different allocation strategies.

### 3. Deadlock Management

Demonstrates how operating systems identify safe resource allocation states and detect potential deadlocks.

**Implemented Algorithms:**

- **Banker's Algorithm:** Determines whether the system is in a safe state by evaluating available resources, maximum resource requirements, allocation, and remaining needs.
- **Deadlock Detection Algorithm:** Identifies whether a deadlock exists by examining currently allocated resources and outstanding resource requests.

**Features:**

- Resource allocation matrix.
- Maximum resource requirement matrix.
- Available resource vector.
- Need matrix calculation.
- Safe sequence identification.
- Deadlock detection using current outstanding requests.

### 4. Disk Scheduling

Simulates how operating systems manage disk I/O requests and determine the movement of the disk head.

**Supported Disk Scheduling Algorithms:**

- **FCFS (First Come First Served):** Processes disk requests in their arrival order.
- **SSTF (Shortest Seek Time First):** Selects the request closest to the current disk head position.
- **SCAN (Elevator Algorithm):** Moves the disk head in one direction, servicing requests before reversing direction at the disk boundary.
- **C-SCAN (Circular SCAN):** Services requests in one direction and returns to the opposite end before continuing.

**Performance Analysis:**

- Total head movement.
- Disk head movement sequence.
- Comparison of disk scheduling algorithms.
- Seek distance calculation.

### 5. Reporting and Data Visualization

The project provides automated reporting and performance analysis.

- CSV report generation.
- Algorithm comparison tables.
- Scheduling performance charts using Matplotlib.
- Execution and error logging.
- Generated output files stored in organized directories.

### 6. Bash Automation

Bash is integrated with the Python application to simplify execution and environment management.

- Automatic Python virtual environment creation.
- Dependency installation.
- Application launching through a single script.
- Automated test execution.
- Demonstration mode for sample simulations.

---

## Project Architecture

```text
OS-RESOURCE-MANAGER/
│
├── data/
│   ├── processes.csv
│   └── disk_requests.json
│
├── src/
│   ├── scheduler.py
│   │   └── CPU Scheduling Algorithms
│   │
│   ├── memory.py
│   │   └── Memory Allocation Algorithms
│   │
│   ├── deadlock.py
│   │   └── Banker's Algorithm and Deadlock Detection
│   │
│   ├── disk.py
│   │   └── Disk Scheduling Algorithms
│   │
│   ├── reporting.py
│   │   └── CSV Reports, Charts and Logging
│   │
│   └── main.py
│       └── Main Application and Menu Controller
│
├── tests/
│   └── Algorithm and Validation Tests
│
├── results/
│   └── Generated Reports and Charts
│
├── logs/
│   └── app.log
│
├── requirements.txt
├── run.sh
└── README.md
```

---

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | Implementation of OS algorithms |
| Bash Shell Scripting | Automation and application launching |
| Matplotlib | Performance visualization and charts |
| CSV | Process input and report generation |
| JSON | Disk scheduling input data |
| Pytest / unittest | Algorithm and validation testing |
| Ubuntu Linux | Development and execution environment |
| Visual Studio Code | Code development and debugging |

---

## Installation and Setup

### System Requirements

- Ubuntu Linux
- Python 3.10 or newer
- Python virtual environment support
- pip package manager
- Visual Studio Code (recommended)

### Step 1: Install Required Packages

Open the Ubuntu terminal and execute:

```bash
sudo apt update
sudo apt install python3 python3-venv python3-pip
```

### Step 2: Open the Project Directory

Navigate to the extracted project folder:

```bash
cd os-resource-manager
```

### Step 3: Give Execution Permission to Bash Script

```bash
chmod +x run.sh
```

### Step 4: Launch the Application

Execute the following command:

```bash
./run.sh
```

The Bash launcher automatically creates a Python virtual environment, installs the required dependencies during the first normal launch, and starts the application menu.

---

## Application Execution Commands

### 1. Start the Application

```bash
./run.sh
```

Launches the interactive OS Resource Manager menu.

### 2. Run Complete Demonstration

```bash
./run.sh --demo
```

Executes predefined sample simulations for CPU scheduling, memory allocation, deadlock handling, and disk scheduling. Generates sample reports and output files.

### 3. Run Automated Tests

```bash
./run.sh --test
```

Executes the automated test suite to verify algorithm correctness and input validation.

---

## Theoretical Background and Important Formulas

### 1. CPU Scheduling Metrics

| Metric | Formula | Description |
|---|---|---|
| Completion Time (CT) | Last execution time | Time at which a process finishes |
| Turnaround Time (TAT) | CT − AT | Total time spent in the system |
| Waiting Time (WT) | TAT − BT | Time spent waiting in the ready queue |
| Response Time (RT) | First CPU Start − AT | Time until the process first receives CPU |
| Average Waiting Time | ΣWT / N | Average waiting time of all processes |
| Average Turnaround Time | ΣTAT / N | Average turnaround time of all processes |
| Average Response Time | ΣRT / N | Average response time of all processes |

Where:

- AT = Arrival Time
- BT = Burst Time
- CT = Completion Time
- N = Total Number of Processes

### 2. Memory Allocation

| Algorithm | Allocation Strategy |
|---|---|
| First Fit | Selects the first suitable memory block |
| Best Fit | Selects the smallest suitable memory block |
| Worst Fit | Selects the largest suitable memory block |

**Internal Fragmentation:** Unused memory inside an allocated block.

**External Fragmentation:** Free memory distributed across multiple non-contiguous blocks.

This project models variable-sized contiguous allocation with block splitting, allowing leftover free space to be reused.

### 3. Deadlock Management

Four necessary conditions for deadlock:

1. Mutual Exclusion
2. Hold and Wait
3. No Preemption
4. Circular Wait

**Banker's Algorithm:**

```text
Need = Maximum - Allocation
```

The algorithm checks whether a safe execution sequence exists for all processes.

**Deadlock Detection:**

Uses the current allocation, available resources, and outstanding requests to determine whether processes can complete.

### 4. Disk Scheduling

| Algorithm | Working Principle |
|---|---|
| FCFS | Services requests in arrival order |
| SSTF | Services the nearest disk request |
| SCAN | Moves towards a disk boundary and reverses |
| C-SCAN | Services requests in one direction with circular return |

**Total Head Movement:**

```text
Total Head Movement =
Sum of absolute differences between
consecutive disk head positions.
```

The SCAN and C-SCAN implementations account for disk-boundary movement according to their configured direction and implementation assumptions.

---

## Input Data Format

### Process Input (processes.csv)

The application accepts process information through a CSV file.

```csv
pid,arrival,burst,priority,memory
P1,0,5,2,100
P2,1,3,1,200
P3,2,8,3,150
P4,3,6,2,120
```

**Input Parameters:**

- `pid`: Unique process identifier.
- `arrival`: Process arrival time.
- `burst`: CPU burst time.
- `priority`: Process priority; lower numerical values indicate higher priority.
- `memory`: Memory required by the process.

### Disk Scheduling Input

Disk request information is stored in:

```text
data/disk_requests.json
```

It contains the disk request sequence and related input values used by the application.

---

## Output and Generated Reports

All generated reports are stored in the `results/` directory.

The application produces:

- CPU scheduling performance comparison.
- Process execution metrics.
- CSV reports.
- Scheduling comparison chart.
- Memory allocation results.
- Deadlock safety and detection results.
- Disk scheduling head movement comparisons.

Application activity and errors are recorded in:

```text
logs/app.log
```

The comparison chart is generated when Matplotlib is installed.

---

## Testing and Validation

The project includes automated tests to verify the correctness and reliability of the implemented algorithms.

**Testing Coverage:**

- CPU scheduling algorithm validation.
- Preemptive and non-preemptive scheduling behaviour.
- Round Robin time quantum handling.
- Memory allocation and block splitting.
- Banker's algorithm safe-state verification.
- Deadlock detection.
- Disk scheduling head movement calculations.
- Invalid input and boundary-condition validation.

Run the complete test suite:

```bash
./run.sh --test
```

The developed project has been tested with 16 automated test cases, all passing in the development test run.

---

## Project Objectives

1. To understand the internal resource management mechanisms of an operating system.
2. To implement and compare different CPU scheduling algorithms.
3. To demonstrate memory allocation strategies and memory utilization.
4. To understand deadlock prevention concepts and implement safety and detection algorithms.
5. To simulate disk scheduling techniques and evaluate disk head movement.
6. To develop an integrated application using Python and Bash.
7. To analyse algorithm performance through reports and visualizations.

---

## Limitations

- This is an educational operating system simulator, not an actual kernel-level resource manager.
- CPU scheduling calculations do not include context-switch overhead.
- Memory management is based on a simplified contiguous allocation model.
- The application uses predefined sample data for its demonstration workflow.
- Banker's safety checking and deadlock detection are implemented as separate operations.
- Performance results depend on the selected input data and algorithm assumptions.

---

## Future Scope

- Development of a Streamlit-based graphical user interface.
- Interactive process and memory input through a web dashboard.
- Real-time algorithm execution visualization.
- Additional scheduling algorithms such as Multilevel Queue and Multilevel Feedback Queue.
- Paging and segmentation simulation.
- Additional disk scheduling algorithms such as LOOK and C-LOOK.
- Interactive deadlock detection with custom resource matrices.
- PDF report generation and advanced performance analytics.
- Comparison of algorithm performance using custom datasets.

---

## Conclusion

The **OS Resource Manager** provides a practical implementation of important operating system concepts through an integrated Python and Bash application. It demonstrates how operating systems manage CPU scheduling, memory allocation, deadlocks, and disk I/O operations.

By implementing multiple algorithms and analysing their performance, this project helps understand the advantages, limitations, and working principles of different resource management techniques.

The project combines theoretical operating system concepts with practical programming, automation, testing, and data visualization, making it a comprehensive academic implementation of Operating System resource management.

---
