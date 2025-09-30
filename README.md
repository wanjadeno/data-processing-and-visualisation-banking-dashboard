# Data Processing & Visualization — Banking Dashboard

A TypeScript + React dashboard for **processing, validating, and visualizing banking transaction data**. The project demonstrates how to normalize raw CSV inputs, detect anomalies, and provide branch-level insights using modern web technologies.

---

## Features

* **CSV Parsing & Cleaning**

  * Web Worker–based parser for smooth, non-blocking file handling.
  * Normalization of transaction amounts, dates, and branch names.
  * Validation to filter out invalid or malformed records.

* **Analytics & Aggregation**

  * Branch-level transaction totals and counts.
  * Detection of anomalous transactions using Median Absolute Deviation (MAD).
  * Extensible utility functions for adding new aggregation logic.

* **Interactive Visualizations**

  * Branch-level totals chart built with [Recharts](https://recharts.org/).
  * Tabular display of anomalous transactions.
  * Responsive layout for use on desktop and mobile devices.

* **Developer-Friendly**

  * Written in **TypeScript** with strict types for safety.
  * Unit-tested normalization and validation functions with **Vitest**.
  * Modular structure for easy extension and maintenance.

---

## Tech Stack

* **Frontend:** React + TypeScript (via Vite)
* **Data Parsing:** PapaParse (in a Web Worker)
* **Charts:** Recharts
* **Testing:** Vitest + React Testing Library
* **Build Tooling:** Vite

---

## Project Structure

```
src/
├── components/        # Reusable UI components (charts, tables)
├── utils/             # Core data normalization, validation, aggregators
├── workers/           # Web Worker for CSV parsing
├── tests/             # Unit tests
├── App.tsx            # Main app container
├── main.tsx           # Entry point
└── types.ts           # Shared type definitions
```

---

## Getting Started

### Prerequisites

* Node.js ≥ 18
* npm (comes with Node)

### Installation

```bash
git clone https://github.com/dennis-wanja/data-processing-and-visualisation-banking-dashboard.git
cd data-processing-and-visualisation-banking-dashboard
npm install
```

### Running the App

```bash
npm run dev
```

Open [http://localhost:5173](http://localhost:5173) in your browser.

### Running Tests

```bash
npm run test
```

---

## Usage

1. Start the app and open it in your browser.
2. Upload a banking transaction CSV file.

   * **Required columns:**
     `transactionId`, `branch`, `amount`, `date`
3. The dashboard will:

   * Clean and validate rows.
   * Display summary stats.
   * Show a **bar chart** of branch totals.
   * List any **anomalous transactions** in a table.

---

## Sample Data

You can test the dashboard quickly using this sample dataset. Save it as **`sample.csv`** and upload it through the dashboard.

```csv
transactionId,branch,amount,date
T001,Nairobi,1200,2024-01-05
T002,Nakuru,800,2024-01-07
T003,Nairobi,450,2024-01-08
T004,Kisumu,5000,2024-01-10
T005,Nakuru,200,2024-01-11
T006,Nairobi,10000,2024-01-12
T007,Kisumu,300,2024-01-13
T008,Nakuru,700,2024-01-14
```

* Nairobi shows higher total volume.
* One unusually large transaction (`T006`) should appear in the **anomalies list**.

---

## Roadmap

* [ ] Add date-range filters for visualizations.
* [ ] Expand anomaly detection with z-scores and rolling windows.
* [ ] Add export functionality for cleaned data.
* [ ] Integrate authentication and role-based dashboards.

---

## License

This project is open-source and available under the [MIT License](LICENSE).

---

## Author

Built with ❤️ by **DENNIS WANJA**
📊 Focused on data processing, visualization, and software development.
