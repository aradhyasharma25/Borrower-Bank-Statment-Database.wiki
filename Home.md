Welcome to the Borrower-Bank-Statement-Database wiki!

## **Problem Statement**

Managing customer information, particularly their demographic details and history of bank statements, was becoming increasingly challenging due to the reliance on individual Excel files for each customer. Each Excel file contained multiple worksheets to store different types of information for the same customer. This fragmented approach made it difficult to consolidate, update, and manage the data efficiently. To streamline this process and ensure that all customer data could be easily saved and updated, we decided to transition to a database system, with MySQL chosen as the preferred platform due to its robustness and scalability.

## **Approach**
To address this problem, the following approach was taken:

1. **Data Import and Structuring**:
   - I utilized Jupyter Notebook, a powerful tool for data analysis and visualization, to import each customer's Excel file. This allowed me to read the various worksheets and transform the data into a structured format.
   - Each worksheet's data was converted into data frames, providing a clean and organized representation of the information. This structuring was crucial for ensuring that the data could be seamlessly integrated into the database.

2. **Database Connection and Updating**:
   - With the data frames prepared, I established a connection between Jupyter Notebook and the MySQL database. This involved configuring the necessary parameters to enable smooth data transfer.
   - The next step was to update the database with the newly structured data. The code was designed to be iterative, meaning that every time it is executed with an additional customer's data, the database is updated accordingly. This ensures that the database remains current without the need for manual intervention.

3. **Continuous Integration**:
   - Our solution was designed to be dynamic and scalable. As new customer data becomes available, it can be easily imported, structured, and uploaded to the MySQL database using the same Jupyter Notebook framework.
   - This approach not only simplifies the process of updating customer information but also ensures that the data integrity is maintained across the system.

By implementing this solution, the efficiency and reliability of managing customer data have significantly improved. The transition from individual Excel files to a centralized MySQL database enables better data management, faster updates, and easier access to comprehensive customer information.