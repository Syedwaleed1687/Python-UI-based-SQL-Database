# Python UI for SQL Database Management

## Project Overview

This project is a Python-based interactive application designed to simplify SQL database management through a user-friendly interface. It integrates Python with MySQL to perform database operations, manage inventory records, and handle product reordering workflows.

The application provides an intuitive interface for interacting with SQL data without requiring users to manually execute SQL queries for every operation.

## Key Features

- **Interactive User Interface:** Built using Streamlit for easy database interaction.
- **MySQL Integration:** Connects Python with a MySQL database to perform database operations.
- **Product Management:** Manage and retrieve product information.
- **Inventory Management:** Track stock entries and inventory records.
- **Reorder Management:** Place and manage product reorder requests.
- **Order Receiving:** Update reorder status when products are received.
- **Database Operations:** Execute database queries through Python functions.

## Technologies Used

- Python
- MySQL
- Streamlit
- Pandas
- SQL
- CSV

## Project Structure

```text
Python-UI-based/
│
├── app.py
├── db_functions.py
├── Python UI for SQL Databases.sql
├── dataset/
│   ├── products.csv
│   ├── reorders.csv
│   ├── shipments.csv
│   ├── stock_entries.csv
│   └── suppliers.csv
│
├── requirements.txt
└── README.md
```

## Installation and Setup

1. Clone the repository:

```bash
git clone https://github.com/YOUR_USERNAME/YOUR_REPOSITORY.git
```

2. Navigate to the project directory:

```bash
cd Python-UI-based
```

3. Create and activate a virtual environment:

```bash
python -m venv .venv
source .venv/bin/activate
```

4. Install the required dependencies:

```bash
pip install -r requirements.txt
```

5. Configure your MySQL database using the provided SQL script and update the database connection settings in your application.

6. Run the application:

```bash
streamlit run app.py
```

## Learning Outcomes

- Practical implementation of Python and MySQL integration.
- Understanding database connectivity and SQL operations.
- Building interactive applications using Streamlit.
- Managing inventory and product reordering workflows.
- Working with structured datasets and relational databases.

## Author

Developed as a Python and SQL database management project.
