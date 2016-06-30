## Database Design

**Note**, some diagrams are out of date, however the overall direction and design remains the same. Patrick Dean created the design for the "Budget Buddy" application. It's back end is written for MySQL. Here is the database schema design:

![Budget Buddy DB Schema Design](https://cloud.githubusercontent.com/assets/16711839/16095072/0858bb4e-3311-11e6-8e78-a815f17e30e4.PNG)

Here is an Entity Relationship Diagram representing the above schema:

![Budget Buddy ERD](https://cloud.githubusercontent.com/assets/16711839/16095071/084cabba-3311-11e6-94c3-a8f561ca86c6.PNG)

Here is a reversed engineered ERD built from the MySQL Scripts that build the Budget Buddy Database: 

![MySQL Workbench ERD](https://raw.githubusercontent.com/pdean1/CS6920-Group-4-Project/master/OtherFiles/Database/Design/Workbench_ERD.PNG)

### Design Considerations

- Tables
  - **Users**
    - This table contains the data necessary for a user to be able to log in using a _email_ and _password_ combination. Possible improvements include adding Name information to help improve personalization of Budget Buddy, but currently there are no plans to do so.
  - **Categories** - Help distinguish different categories of sub type records (bills, earnings, and expenses).
    - _BillCategories_
	  - Contains the categories for bills
    - _EarningCategories_
	  - Contains the categories for earnings
    - _ExpenseCategories_
	  - Contains the categories for expenses
  - **BudgetTypes**
    - This table contains the possible types of budgets the application can manipulate
  - **Budgets**
    - This table can be attaches a user to the various records in their budget.
  - **Records**
    - The **Records** table defines simple fields that the _Bills_, _Records_, and _Earnings_ table have in common
    - _Bills_
	  - Contains information pertaining to a user's bill
    - _Expenses_
	  - Contains information regarding a user's encountered expense
    - _Earnings_
	  - Contains information regarding a user's earning	

## Getting Started

### What you will need

You will need a way to manipulate a MySQL Database ([Toad for MySQL] (http://software.dell.com/products/toad-for-mysql/), [MySQL Workbench] (https://www.mysql.com/products/workbench/), [etc.] (http://lmgtfy.com/?q=How+can+I+make+changes+to+a+mysql+database)), and the [DB Scripts] (https://github.com/pdean1/CS6920-Group-4-Project/tree/master/OtherFiles/Database/Scripts) located in the [Repository] (https://github.com/pdean1/CS6920-Group-4-Project).

### Steps for setting up the database
1. Start up your preferred tool to manipulate a MySQL database instance
1. Download the [scripts] (https://github.com/pdean1/CS6920-Group-4-Project/tree/master/OtherFiles/Database/Scripts)or copy and paste them into a script editor
1. Run the [scripts] (https://github.com/pdean1/CS6920-Group-4-Project/tree/master/OtherFiles/Database/Scripts) in the following order
  1. [CreateDatabaseAndTableScripts.sql] (https://github.com/pdean1/CS6920-Group-4-Project/blob/master/OtherFiles/Database/Scripts/CreateDatabaseAndTableScripts.sql)
  1. [CreateViewScripts.sql] (https://github.com/pdean1/CS6920-Group-4-Project/blob/master/OtherFiles/Database/Scripts/CreateViewScripts.sql)
  1. [PopulateTableScripts.sql] (https://github.com/pdean1/CS6920-Group-4-Project/blob/master/OtherFiles/Database/Scripts/PopulateTableScripts.sql)
1. You are ready to go!