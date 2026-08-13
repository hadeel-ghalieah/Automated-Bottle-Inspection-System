# Automated-Bottle-Inspection-System
# Automated Bottle Fault Detection System

An automated quality control and computer vision pipeline designed to inspect beverage bottling lines in real-time. This project uses OpenCV to analyze bottle images and detect common manufacturing defects, including liquid fill levels and cap placement.

---

## Key Features

* **Fill-Level Verification:** Analyzes liquid levels to detect overfilled or underfilled bottles.
* **Cap Inspection:** Checks for missing, misaligned, or improperly sealed bottle caps.
* **Fault Classification:** Categorizes pass/fail status per unit to streamline quality assurance workflows.

---

## File Structure & Scripts

| File Name | Description |
| :--- | :--- |
| `CheckBottel.py` | Main script for overall bottle inspection and feature extraction. |
| `CheckCap.py` | Dedicated script for detecting cap presence and alignment. |
| `CheckOverFilled.py` | Script designed to measure and evaluate liquid volume levels. |
| `Images/` | Directory containing test image datasets for inspection scripts. |

---

## Prerequisites & Installation

Ensure you have Python installed on your system along with the required image processing libraries.

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/YOUR-USERNAME/Automated-Bottle-Inspection-System.git](https://github.com/YOUR-USERNAME/Automated-Bottle-Inspection-System.git)
   cd Automated-Bottle-Inspection-System
