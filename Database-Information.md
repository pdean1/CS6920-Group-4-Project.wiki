## Database Design

Patrick Dean created the design for the "Budget Buddy" application. It's back end is written for MySQL. Here is the database schema design:

![Budget Buddy DB Schema Design](https://cloud.githubusercontent.com/assets/16711839/16095072/0858bb4e-3311-11e6-8e78-a815f17e30e4.PNG)

Here is an Entity Relationship Diagram representing the above schema:

![Budget Buddy ERD](https://cloud.githubusercontent.com/assets/16711839/16095071/084cabba-3311-11e6-94c3-a8f561ca86c6.PNG)

Here is a reversed engineered ERD built from the MySQL Scripts that build the Budget Buddy Database: 

![MySQL Workbench ERD](https://raw.githubusercontent.com/pdean1/CS6920-Group-4-Project/master/OtherFiles/Database/Design/Workbench_ERD.PNG)

### Design Considerations

- Tables
  - Users
    - This table contains the data necessary for a user to be able to log in using a email and password combination. Possible improvements include adding Name information to help improve personalization of Budget Buddy, but currently there are no plans to do so.
  - Categories
    - BillCategories
    - EarningCategories
    - ExpenseCategories
  - BudgetTypes
  - Budgets
  - Records
    - Bills
    - Records
    - Earnings

## Getting Started

### What you will need

### Steps for setting up the database