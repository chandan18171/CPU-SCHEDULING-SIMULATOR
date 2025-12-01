CPU Scheduling Simulator (Web-Based)

A modern, interactive, web-based CPU Scheduling Simulator built using HTML, CSS, and JavaScript.
This project visually demonstrates how different CPU scheduling algorithms work by generating Gantt charts, process statistics, system metrics, and dynamic histogram charts.

Perfect for Operating Systems coursework, demonstrations, and scheduling algorithm visualization.




🚀 Features

Interactive Web Interface — No installation required

Add / Remove Processes Dynamically

Gantt Chart Visualization for every algorithm

Histogram Chart using Chart.js (Waiting Time vs Turnaround Time)



Real-time Statistics Panel showing:

Waiting Time

Turnaround Time

Response Time

Throughput

Total Execution Time





Supports 6 Scheduling Algorithms:

FCFS (First Come First Serve)

SJF Non-Preemptive

SJF Preemptive (SRTF)

Priority Non-Preemptive

Priority Preemptive

Round Robin (RR) with customizable time quantum






📌 Technologies Used

HTML5

CSS3

Vanilla JavaScript

Chart.js for histograms

FontAwesome for icons





🖥️ How to Run the Project

Simply open the index.html file in any browser:

CPU-Scheduler/
 ├── index.html
 ├── (optional) screenshots/
 └── README.md


Double-click index.html → The simulator starts instantly.

No server required.



📝 How to Use
1. Add Processes

Enter:

Process ID

Burst Time

Arrival Time

Priority

Click Add Process → It appears in the list.




2. Choose a Scheduling Algorithm

Select from dropdown:

FCFS

SJF (Non/Preemptive)

Priority (Non/Preemptive)

Round Robin

If RR is selected → Time Quantum input appears automatically.



3. Run the Scheduler

Click Run Scheduler to generate:

Gantt Chart

Detailed text output

Process metrics

System metrics

Histogram chart



4. Clear Everything

Click Clear All to reset all processes & charts.

📊 Outputs Provided
✔ Gantt Chart

A horizontal block representation of CPU execution order, e.g.:

| P1 (0–3) | P2 (3–7) | P3 (7–10) |

✔ Process Statistics

Includes:

Waiting Time

Turnaround Time

Response Time

✔ System Statistics

Includes:

Average Waiting Time

Average Turnaround Time

Throughput

Total Execution Time




✔ Histogram

Automatically visualizes per-process:

Waiting Time

Turnaround Time




🗂️ Project Structure
CPU-Scheduler/
│── index.html        # Main application (HTML + CSS + JS in one file)
│── README.md         # Documentation
└── assets/           # Optional images/screenshots




🧩 Algorithms Implemented

Each algorithm handles:

Idle CPU time

Dynamic arrivals

Preemption logic

Waiting & turnaround calculation

Response time tracking



1. First Come First Serve (FCFS)

Simple queue-based scheduling.

2. SJF Non-Preemptive

Shortest job chosen among available processes.

3. SRTF (Preemptive SJF)

Dynamically preempts based on shortest remaining burst time.

4. Priority Non-Preemptive

Lower number = higher priority.

5. Priority Preemptive

Preempts running process if a higher priority process arrives.

6. Round Robin

Time slicing with a configurable quantum.
