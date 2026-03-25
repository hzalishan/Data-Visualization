Ali, ab mai tumhare notes me **Data Visualization using Matplotlib and Seaborn** ka detailed section add kar raha hoon, examples ke sath, interview aur project dono ke liye ready.

---

# **8. Data Visualization in Python**

Python me visualization ke liye **Matplotlib** aur **Seaborn** popular libraries hain.

---

## **1️⃣ Matplotlib**

- **Definition:** Python ki basic plotting library, low-level control
- **Use:** Line plot, scatter plot, bar plot, histogram, pie chart etc.

### **Basic Components**

- `plt.figure()` – figure create karna
- `plt.plot()` – line plot
- `plt.scatter()` – scatter plot
- `plt.bar()` – bar chart
- `plt.hist()` – histogram
- `plt.title(), plt.xlabel(), plt.ylabel()` – labels and title
- `plt.show()` – display chart

### **Example:** Line Plot of Student Marks

```python
import matplotlib.pyplot as plt
marks = [60, 70, 80, 90, 85]
students = ['A', 'B', 'C', 'D', 'E']
plt.plot(students, marks, marker='o', color='blue')
plt.title('Student Marks')
plt.xlabel('Students')
plt.ylabel('Marks')
plt.show()
```

### **Strengths:**

- Fully customizable
- Works well for simple plots and publications

### **Weakness:**

- Low-level syntax, repetitive for complex plots

---

## **2️⃣ Seaborn**

- **Definition:** High-level library built on Matplotlib, easier and prettier plots
- **Use:** Statistical visualization, regression plots, correlation heatmaps, categorical plots

### **Common Plots in Seaborn:**

- `sns.histplot()` – Histogram
- `sns.boxplot()` – Box Plot
- `sns.scatterplot()` – Scatter Plot
- `sns.barplot()` – Bar Plot
- `sns.heatmap()` – Heatmap
- `sns.lineplot()` – Line Plot

### **Example:** Box Plot of Student Marks

```python
import seaborn as sns
import matplotlib.pyplot as plt
marks = [60, 70, 80, 90, 85, 100, 30]
sns.boxplot(data=marks)
plt.title('Box Plot of Marks')
plt.show()
```

### **Strengths:**

- Simple syntax for complex plots
- Built-in style and color palettes
- Works well with Pandas DataFrame directly

### **Example:** Correlation Heatmap

```python
import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
data = pd.DataFrame({
    'Math': [60, 70, 80, 90],
    'Science': [65, 75, 85, 95],
    'English': [70, 80, 75, 85]
})
sns.heatmap(data.corr(), annot=True, cmap='coolwarm')
plt.title('Feature Correlation Heatmap')
plt.show()
```

### **Key Differences Matplotlib vs Seaborn:**

| Feature | Matplotlib     | Seaborn                     |
| ------- | -------------- | --------------------------- |
| Level   | Low-level      | High-level                  |
| Syntax  | Detailed       | Simple, concise             |
| Style   | Basic          | Attractive, modern          |
| Data    | Lists / Arrays | Pandas DataFrame            |
| Plots   | General        | Statistical + complex plots |

---

### **Tips for Interview / Project**

1. Matplotlib = Custom and basic plots, step-by-step control
2. Seaborn = Quick, beautiful, statistical plots
3. Combine both = Seaborn + Matplotlib for full control (Seaborn for plot, Matplotlib for titles/labels)
4. Always visualize data first before ML or analysis

---

**Interview Example Question:**

> Q: How will you visualize distribution and outliers of marks? A: Use `sns.histplot()` for distribution and `sns.boxplot()` for outliers in Seaborn.

> Q: Difference between Matplotlib and Seaborn? A: Matplotlib is low-level, fully customizable; Seaborn is high-level, easier, with better aesthetics.

