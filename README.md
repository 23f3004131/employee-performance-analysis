# Employee Performance Analysis

## Business Case
Retail company workforce analysis for strategic planning and resource allocation decisions.

## Files in this Repository
- `employee_data.csv` - Dataset containing 100 employee records across 6 departments
- `employee_analysis.py` - Python script for data analysis and visualization
- `employee_analysis.html` - Complete analysis report with embedded visualization
- `department_distribution.png` - Department distribution histogram

## Key Findings
- **R&D Department Frequency Count: 22 employees (22% of workforce)**
- Total Employees: 100
- Number of Departments: 6 (Finance, HR, IT, Marketing, R&D, Sales)
- R&D shows high performance metrics and employee satisfaction

## Email Verification
Analysis prepared by: **23f3004131@ds.study.iitm.ac.in**

## How to Run
1. Install dependencies:
   ```bash
   pip install pandas matplotlib seaborn
   ```

2. Run the analysis:
   ```bash
   python employee_analysis.py
   ```

3. Open `employee_analysis.html` in a browser to view the complete report

## Instructions to Publish to GitHub

### Step 1: Initialize Git Repository (if not already done)
```bash
git init
git add .
git commit -m "Initial commit: Employee Performance Analysis"
```

### Step 2: Create GitHub Repository
1. Go to https://github.com
2. Click "New repository" (+ icon in top right)
3. Name it: `employee-performance-analysis` (or any name you prefer)
4. Keep it PUBLIC (important for raw URL access)
5. Don't initialize with README (we already have files)
6. Click "Create repository"

### Step 3: Push to GitHub
```bash
git remote add origin https://github.com/YOUR_USERNAME/employee-performance-analysis.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your GitHub username.

### Step 4: Get the Raw GitHub URL
After pushing, the raw URL for the HTML file will be:
```
https://raw.githubusercontent.com/YOUR_USERNAME/employee-performance-analysis/main/employee_analysis.html
```

## Example Raw URL Format
```
https://raw.githubusercontent.com/username/employee-performance-analysis/main/employee_analysis.html
```

## What This Analysis Does
✅ Loads employee performance data  
✅ Calculates R&D department frequency count (prints to console)  
✅ Creates department distribution histogram with R&D highlighted  
✅ Generates comprehensive HTML report with:
   - Executive summary
   - Key statistics
   - Embedded visualization
   - Python code
   - Strategic recommendations

## Technologies Used
- Python 3.12
- pandas - Data manipulation
- matplotlib - Visualization
- seaborn - Statistical plotting
- HTML5/CSS3 - Report presentation
