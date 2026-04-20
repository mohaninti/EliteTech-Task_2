# EliteTech-Task_2
!pip install reportlab matplotlib
import pandas as pd

data = {
    "Name": ["Alice", "Bob", "Charlie", "Diana", "Evan", "Frank"],
    "Department": ["Engineering", "Marketing", "Engineering", "HR", "Marketing", "Engineering"],
    "Salary": [80000, 60000, 95000, 50000, 65000, 72000],
    "Experience": [5, 3, 7, 2, 4, 6]
}

df = pd.DataFrame(data)
df.to_csv("data.csv", index=False)

df

import os
import statistics
from collections import defaultdict
import pandas as pd
import matplotlib.pyplot as plt

from reportlab.lib.pagesizes import letter
from reportlab.platypus import SimpleDocTemplate, Paragraph, Spacer, Image, Table, TableStyle
from reportlab.lib import colors
from reportlab.lib.styles import getSampleStyleSheet

# Paths
INPUT_FILE = "data.csv"
OUTPUT_DIR = "output"
PDF_FILE = os.path.join(OUTPUT_DIR, "report.pdf")
CHART_FILE = os.path.join(OUTPUT_DIR, "chart.png")

os.makedirs(OUTPUT_DIR, exist_ok=True)

# -----------------------------
# STEP 1: LOAD DATA
# -----------------------------
df = pd.read_csv(INPUT_FILE)

# -----------------------------
# STEP 2: ANALYSIS
# -----------------------------
summary = {
    "count": len(df),
    "avg_salary": df["Salary"].mean(),
    "max_salary": df["Salary"].max(),
    "min_salary": df["Salary"].min()
}

dept_avg = df.groupby("Department")["Salary"].mean().to_dict()

# -----------------------------
# STEP 3: CHART
# -----------------------------
plt.figure(figsize=(6, 4))
plt.bar(dept_avg.keys(), dept_avg.values(), color="teal")
plt.title("Average Salary by Department")
plt.xlabel("Department")
plt.ylabel("Average Salary")
plt.tight_layout()
plt.savefig(CHART_FILE)
plt.close()

# -----------------------------
# STEP 4: PDF GENERATION
# -----------------------------
doc = SimpleDocTemplate(PDF_FILE, pagesize=letter)
styles = getSampleStyleSheet()

elements = []

# Title
elements.append(Paragraph("Automated Report", styles['Title']))
elements.append(Spacer(1, 12))

# Summary
elements.append(Paragraph("Summary Statistics", styles['Heading2']))
elements.append(Spacer(1, 8))

summary_text = f"""
Total Records: {summary['count']}<br/>
Average Salary: ${summary['avg_salary']:.2f}<br/>
Max Salary: ${summary['max_salary']:.2f}<br/>
Min Salary: ${summary['min_salary']:.2f}
"""
elements.append(Paragraph(summary_text, styles['Normal']))
elements.append(Spacer(1, 12))

# Table
elements.append(Paragraph("Department-wise Salary", styles['Heading2']))
elements.append(Spacer(1, 8))

table_data = [["Department", "Average Salary"]]
for dept, avg in dept_avg.items():
    table_data.append([dept, f"${avg:.2f}"])

table = Table(table_data)
table.setStyle(TableStyle([
    ("BACKGROUND", (0, 0), (-1, 0), colors.darkblue),
    ("TEXTCOLOR", (0, 0), (-1, 0), colors.white),
    ("ALIGN", (0, 0), (-1, -1), "CENTER"),
    ("GRID", (0, 0), (-1, -1), 1, colors.black)
]))

elements.append(table)
elements.append(Spacer(1, 20))

# Chart
elements.append(Paragraph("Visualization", styles['Heading2']))
elements.append(Spacer(1, 10))
elements.append(Image(CHART_FILE, width=400, height=250))

# Build PDF
doc.build(elements)

print("✅ Report generated:", PDF_FILE)
from google.colab import files
files.download("output/report.pdf")
