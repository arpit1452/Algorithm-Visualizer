# Algorithm Visualization Platform 🚀

![React](https://img.shields.io/badge/react-%2320232a.svg?style=for-the-badge&logo=react&logoColor=%2361DAFB)
![TailwindCSS](https://img.shields.io/badge/tailwindcss-%2338B2AC.svg?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Netlify](https://img.shields.io/badge/netlify-%23000000.svg?style=for-the-badge&logo=netlify&logoColor=#00C7B7)

An interactive, educational platform designed to visualize complex Sorting, Searching, and Scheduling algorithms. Built with React for dynamic state management and customized Google Charts for timeline visualizations.

🔗 **Live Demo:** [View on Netlify](https://storied-cuchufli-cc7e27.netlify.app/)

---

## 📖 Overview

This project serves as a comprehensive visual aid for students and developers to understand the internal mechanics of popular algorithms. It features a hybrid architecture:
-   **React Frontend:** Handles the interactive state and animation for Searching and Sorting algorithms.
-   **Embedded Static Module:** A highly optimized, vanilla JavaScript module within the `public` directory specifically designed for precise CPU Scheduling simulations using Gantt charts.

## ✨ Features

-   **Algorithmic Animations:** Step-by-step visualization of sorting and searching processes.
-   **CPU Scheduling Simulation:**
    -   Interactive Gantt Charts (Google Charts)
    -   Timeline Views
    -   Detailed Process Statistics (Wait Time, Turnaround Time, etc.)
-   **Customizable Inputs:** User-defined array sizes, animation speeds, and process attributes (Arrival Time, Burst Time, Priorities).
-   **Responsive Design:** optimized for various screen sizes using Tailwind CSS and custom media queries.

## 🛠️ Tech Stack

-   **Frontend:** React.js (v18), Create React App
-   **Styling:** Tailwind CSS, Vanilla CSS (Glassmorphism effects)
-   **Visualization:**
    -   **Chart.js**: Statistical bar/line charts.
    -   **Google Charts**: Gantt and Timeline visualizations.
    -   **tsparticles**: Interactive background particle effects.
-   **Deployment:** Netlify (Frontend) / Render (Legacy Backend services removed for this release).

## 🧩 Algorithms Covered

### 🔍 Searching Algorithms
-   **Linear Search:** Sequential checking of elements.
-   **Binary Search:** Divide and conquer on sorted arrays.
-   **Ternary Search:** Divide into three parts for faster convergence.

### 📶 Sorting Algorithms
-   **Bubble Sort:** Pairwise swapping of adjacent elements.
-   **Quick Sort:** Partitioning based on a pivot.
-   **Insertion Sort:** Building a sorted array one item at a time.

### ⏱️ Scheduling Algorithms (CPU)
-   **FCFS (First-Come, First-Served)**
-   **SJF (Shortest Job First)**
-   **SRTF (Shortest Remaining Time First)**
-   **LJF (Longest Job First)**
-   **LRTF (Longest Remaining Time First)**
-   **Round Robin (RR)** with custom Time Quantum.
-   **Priority Scheduling** (Preemptive & Non-preemptive).
-   **HRRN (Highest Response Ratio Next)**.

## 🚀 Getting Started

### Prerequisites
-   Node.js (v14 or higher)
-   npm or yarn

### Installation

1.  **Clone the repository**
    ```bash
    git clone https://github.com/yourusername/algo-vis.git
    cd algo-vis
    ```

2.  **Install Dependencies**
    ```bash
    cd algo
    npm install
    ```

3.  **Run Locally**
    ```bash
    npm start
    ```
    The app will launch in your browser at `http://localhost:3000`.

## 📂 Project Structure

```
algo/
├── src/                # React Source Code
│   ├── pages/          # Sorting/Searching Logic
│   ├── home/           # Landing Page Components
│   └── App.js          # Main Routing
└── public/
    └── Scheduling/     # Standalone Scheduler Module
        ├── algo.html   # Scheduler Interface
        └── script.js   # Scheduling Logic Engine
```

## 🤝 Contributing
Contributions are welcome! Please fork the repository and create a pull request for any new algorithms or features.

1.  Fork the Project
2.  Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3.  Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4.  Push to the Branch (`git push origin feature/AmazingFeature`)
5.  Open a Pull Request

## 📄 License
Distributed under the MIT License. See `LICENSE` for more information.
