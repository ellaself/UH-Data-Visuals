

# UH Energy Data Explorer

Black-background interactive Streamlit dashboard for the provided University of Hawaiʻi energy workbook.


# UH Energy Explorer

An interactive energy analytics dashboard designed to support sustainability reporting and energy data analysis across the University of Hawaiʻi System.

## Overview

The UH Energy Explorer transforms historical institutional energy datasets into interactive visualizations. The application allows users to explore electricity consumption, generation, and expenditures across UH campuses through dynamic filtering and comparative analysis.

## Features

- Interactive line and bar chart visualizations.
- Dynamic energy measurement selection.
- Adjustable fiscal year range.
- Multi-campus selection and comparison.
- Reactive visualization updates using Dash callbacks.
- Excel data integration and processing.
- Custom dark-mode interface.
- Historical energy trend analysis.

## Technology Stack

- **Python** — Application logic and data processing.
- **Dash** — Interactive web application framework.
- **Plotly** — Interactive data visualization.
- **Pandas** — Data manipulation and analysis.
- **OpenPyXL** — Excel workbook integration.
- **HTML/CSS** — Custom interface design.

## Installation

Create a virtual environment:

```bash
python3 -m venv .venv
source .venv/bin/activate
```

Install dependencies:

```bash
pip install dash plotly pandas openpyxl
```

Run the application:

```bash
python app.py
```

Access the dashboard at:

http://127.0.0.1:8050

## Usage

1. Select an energy measurement.
2. Adjust the fiscal year range.
3. Select the campuses to analyze.
4. Choose a visualization type.
5. Explore historical energy trends.

## Project Objectives

- Improve accessibility to UH energy data.
- Support institutional sustainability reporting.
- Enable data-driven energy management.
- Facilitate comparative analysis across campuses.
- Support institutional energy efficiency and net-zero energy initiatives.

## Future Development

- Automated data synchronization.
- Energy consumption forecasting.
- Downloadable data reports.
- Carbon emissions analysis.
- Net-zero progress monitoring.
- Automated data validation and testing.

## Author

**Ella Self**

Computer Science | University of Hawaiʻi at Mānoa

[Portfolio](https://ellaself.github.io) |
[GitHub](https://github.com/ellaself)

