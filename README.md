# India Data Visualization App

This repository contains a Streamlit-based web application that visualizes various socio-economic parameters across Indian states and districts using Mapbox scatter plots.

![Dashboard Preview](image/1.png)
![Dashboard Preview](image/2.png)
![Dashboard Preview](image/3.png)

## 📌 Features

* Interactive sidebar controls
* View data for **Overall India** or a specific **State**
* Select **Primary** and **Secondary** parameters to visualize
* Map-based scatter plot using **Plotly Mapbox**
* Bubble **size** represents the primary parameter
* Bubble **color** represents the secondary parameter

---

## 🚀 How to Run the App

### **1. Clone the Repository**

```bash
git clone https://github.com/iroshankumar/India-Data-Visualization-App.git
cd India-Data-Visualization-App
```

### **2. Install Dependencies**

Make sure you have Python installed, then run:

```bash
pip install -r requirements.txt
```

### **3. Add the Dataset**

Place your `india.csv` file in the project root directory.

### **4. Run the Streamlit App**

```bash
streamlit run app.py
```

---

## 📂 File Structure

```
📦 project-folder
 ┣ 📄 app.py
 ┣ 📄 india.csv
 ┣ 📄 requirements.txt
 ┗ 📄 README.md
```

---

## 🧠 How It Works

The application:

* Loads `india.csv`
* Extracts unique states
* Lets the user select parameters
* Generates **Scatter Mapbox** plots using Plotly

---

## 📊 Example Code Snippet

```python
fig = px.scatter_mapbox(df, lat="Latitude", lon="Longitude", size=primary, color=secondary,
                        zoom=4, size_max=35, mapbox_style="carto-positron",
                        width=1200, height=700, hover_name='District')
```

---

## 🧾 Requirements

Create a `requirements.txt` with:

```
streamlit
pandas
numpy
plotly
```

---

## 🙌 Contribution

Feel free to open issues or contribute improvements!

---

## 📄 License

This project is open-source and free to use.

---

### ✨ Enjoy exploring India's data visually!
