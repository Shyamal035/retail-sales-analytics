# Intelligent Sales Analytics Dashboard

A fully functional interactive sales analytics dashboard built with **Python**, **Streamlit**, and **Plotly**. This project unveils business trends and key metrics to support data-driven decision-making.

## 📊 Features
- **Session-Based Authentication**: Secure login for dashboard access.
- **Global Filters**: Dynamic filtering by Region, Category, Salesperson, and Date Range.
- **Interactive KPIs**: Total Revenue, Profit, Margin, and Growth.
- **Multi-Level Dashboard**:
  - **Overview**: Time series trends, regional performance, and category distributions.
  - **Advanced Analytics**: Discount impact, profitability analysis, and correlation studies.
  - **Performance Rankings**: Tabular views of top and bottom performers.
- **Report Generation**: Exportable monthly, regional, and category-level summaries.

## 🛠 Tech Stack
- **Framework**: Streamlit
- **Visualization**: Plotly, Matplotlib, Seaborn
- **Data Engineering**: Pandas, Numpy

## 🚀 How to Run

1. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

2. **Set admin passwords:** create a file `.streamlit/secrets.toml` and add:
   ```toml
   admin_password = "choose-your-password"
   manager_password = "choose-another-password"
   ```

3. **Run the application:**
   ```bash
   streamlit run app.py
   ```

4. **Login:** use username `admin` or `manager` with the password you set in `secrets.toml`.

## 📂 Project Structure
- `app.py`: Main entry point and UI layout.
- `utils.py`: Data cleaning, business logic, and charting functions.
- `auth.py`: Session management and authentication logic.
- `requirements.txt`: Project dependencies.
- `Supermart Grocery Sales - Retail Analytics Dataset.csv`: Source dataset.
- - `generate_dataset.py`: Script that generates the synthetic Electronics Store dataset (5,000 rows, seed 42).
- `Electronics Store Sales - Retail Analytics Dataset.csv`: Generated dataset.

> Note: The Supermarket dataset is from Kaggle. The Electronics dataset is synthetically generated for demonstration.
