Open XAMPP.zip File Download as a View Raw to Fully Open file

Download mysql-connector-j-26.10.0 to function

Step-by-Step Installation of Java POS System Using XAMPP and Apache NetBeans

This guide explains how to install, configure, and run your Java Point of Sale (POS) System using:

* XAMPP – For the MySQL database server.

* phpMyAdmin – For importing and managing the database.

* Apache NetBeans – For opening and running the Java POS application.

* MySQL Connector/J – For connecting Java to MySQL.

I also checked your uploaded `XAMPP (1).zip` file. It already contains the Java POS project, database SQL file, and MySQL Connector/J driver.

![CRUD Operation in PHP using MySQL](https://images.openai.com/static-rsc-4/mpRkQJy1jBKZD46DTiRo0MeA0Is1_G8PG2f_Dt9XtqOE5oYVrpDIvbqAIdIczFoljDdIW-_vxXPhhbwYD-cNOm9WBwxDpBZxorHrvCWM8HzFGYDzeHrD1zWJOdrH93pEZB2nyVRc2dUx47C8DqckJ0YzVGrMACKBQ_vrdbt0RCwezJRa0hAGHVDYpd0iXTf1?purpose=fullsize)

1\. XAMPP

Starts the database server and provides phpMyAdmin.

![How to Use phpMyAdmin to Manage WordPress Database? – WebNots](https://images.openai.com/static-rsc-4/QzNw2gfLazb3bbwHpupPMTvV3fXB6P-tmryEakImx258IlvH4dZVhSa6UOfwfEe3Q7HVTZWL894OEKXfj0U99dNMcoc32h10DZrBubEGJwhbma8hImfLYm7ylEnK9EO-lgbdD-r_RSyb2HIkT6wWROKDP3SyicHXE8p8O6YOkCcUzizo7egIUKtIdcr3s2Ji?purpose=fullsize)

2\. phpMyAdmin

Imports the `javapos.sql` database.

![Step-by-step tutorial on how-to develop the Java Desktop Graphical User Interface (GUI) applications using NetBeans IDE with database](https://images.openai.com/static-rsc-4/lCPG9gareJ_14kSa_r-aAXTj98YWllmLQGuuAh1Wlkv_1yeNDbPYaO1NdggFPyWb0SnxXxf9Gy4ViNl6aeFaZi48hunNCqPsXF6mUZQBskHnOS97IlB4erTeZnpyz0pH4u7RMUaGVZ3iLU4gg5lcqLRWKZvCsWovOTcUIv7km_WKfATPGB8JMi5b8nV6jIrq?purpose=fullsize)

3\. Apache NetBeans

Opens, builds, and runs the Java POS application.

PART 1: Install XAMPP

![How to Install XAMPP in Windows? | (With Screenshot)](https://images.openai.com/static-rsc-4/XpX8RXx09WLc9GhJQI2rP-1mpDR24L3h8NEDoJ-EsuUnsEMxTiScOiY-vtnhCf0MD2NbhwxNa1Vn3SXaxVbkHk4Jq4eog5C3OAjqZDJhZ-qSEI_osFbG7_n9SdTtSWtu2Epwb1F3oVONpRQjwGPuFd68aEo7TXrpnTn65TQsFVCr2bStRMYmvWajpYbwGpiF?purpose=fullsize)

Step 1. Download XAMPP

* Open your browser.

* Visit the official website: [Apache Friends – XAMPP](https://www.apachefriends.org/?utm_source=chatgpt.com).

* Download the Windows version.

* Open the downloaded installer.

* Follow the installation instructions.

* Install it in the default directory:

`C:\xampp`

Step 2. Open XAMPP Control Panel

![Tutorial install XAMPP, Paket Lengkap SQL dan MySQL pada Win...](https://images.openai.com/static-rsc-4/u8a666DLL07U-uwSkbAWvg_I1NpJ4XM-V673vnOy0P6RmPPdIVZIcPONbluJFRpLpQ-SIsCH3cSv3DnjTiFPyCB4Z8NaAqVDXGVX2HiJu_UX3ekKEn4-omtIlwhWpnLdAZXqxIDAv_-tlf4yjUbzsRTFQb_YdHEgIRL42PGbz_8iigo-enPJro6g9A6Qp7hO?purpose=fullsize)

* Open the XAMPP Control Panel.

* Find the Apache module.

* Click Start.

* Find the MySQL module.

* Click Start.

Expected result

Both Apache and MySQL should show a green running status.

Important: MySQL is required for the Java POS database. Apache allows you to access phpMyAdmin through your browser.

PART 2: Extract Your Java POS Project

![How to unzip files in Windows (with built-in tools) - Digital Citizen](https://images.openai.com/static-rsc-4/AgPBjGwju_IJxjEqf7HiWYaIYHWK9sxSNWifDPmWhx-saZ85Pz4_U_jvLHQGNlzkMyiH9sSPW51-kXxUhnxlsG7W9a3gKSTbJF8Ok3FblpdCOiRtxZIbGXfkE_YOdfvdQz4HV4S8aFhc7ceLwvXzKSRfn9b3Kd1SfGamyec2I8sFL1rKGVMz86aYDfpzAw4w?purpose=fullsize)

Step 3. Extract the ZIP file

* Locate your downloaded `XAMPP (1).zip`.

* Right-click the ZIP file.

* Select Extract All.

* Choose a location, such as Desktop or Documents.

* Click Extract.

Open the extracted folders until you find:

`XAMPP → JavaPOS_XAMPP`

Your project folder should contain:

* `src` – Java source code.

* `database` – SQL database file.

* `lib` – MySQL Connector/J driver.

* `nbproject` – NetBeans project configuration.

* `build` – Compiled Java files.

* `build.xml` – Project build configuration.

Important: Do not separate these folders. Keep the entire `JavaPOS_XAMPP` project together.

PART 3: Create the MySQL Database

This is one of the most important steps because your Java POS application needs a database to store products, users, and sales transactions.

Step 4. Open phpMyAdmin

![Tutoriel XAMPP : Installer et configurer un serveur de test local - IONOS](https://images.openai.com/static-rsc-4/QB4n7ftWkXJM_APBPO70sy0tpxlk-vIP1K5x0LqvqTVizPbHFiKbzWlVB5r5AAZwuck7ACHd9SDOciVhLapsV1D8B49qPe8e2t3L89v5S8hC1sVDY7OkRY7WjUmnjk3qHXzWIggSxsB4QHcDBLfj3VhYNg19LJIhSTyyjsFcBP4sO0kuqx_g8mrNg-O2WMKW?purpose=fullsize)

* Make sure XAMPP Apache and MySQL are running.

* Open Google Chrome.

* Enter this address:

`http://localhost/phpmyadmin`

4\. Press Enter.

You should see the phpMyAdmin dashboard.

Step 5. Import the database

![3 Ways To Import SQL File In MySQL (Step-By-Step Guide)](https://images.openai.com/static-rsc-4/js6AwNTgXaG-0f6sWVJibh_8T8Q87G6S747MeAzJmHOWZQ7aR8tFUMFpOcCJTQpyeqHDCNhow-070tx4vgDEEVDtZsdKIkngHILfcEci7gQewGwklSQaY9jAUmamP7BDguQ15lfhXaduaz5zdJTk79L823BKo1XgGtRy4tlEkFpPd0Q9MZAXCFITha7idEQI?purpose=fullsize)

* Click the Import tab.

* Click Choose File.

* Find your extracted project folder.

* Open the `database` folder.

* Select `javapos.sql`.

* Scroll down.

* Click Import or Go.

The SQL file is located here:

`JavaPOS_XAMPP/database/javapos.sql`

Step 6. Verify the database

After importing, look at the left side of phpMyAdmin.

You should see a database named:

javapos

Click the database. It should contain these four tables:

| Table      | Purpose                                   |
| ---------- | ----------------------------------------- |
| users      | Stores admin and cashier accounts         |
| products   | Stores product information                |
| sales      | Stores sales transactions                 |
| sale_items | Stores purchased products per transaction |

If these tables appear, your database installation is successful.

PART 4: Open the Java POS Project in NetBeans

Step 7. Open Apache NetBeans

![JavaFX - Installation Using Netbeans](https://images.openai.com/static-rsc-4/T8xd0kf_-YWiUACXRi5FxMgVAypPHjxIRydgjilnYYICwa6U2hg9sB1QRRTlMOjmnksQim5vMtFWGc5Z5e-BwTdWM9pi-Eb3PyMWhyF_IWMFUr9Wau81aMdQEVGfsB3a5qTMS7hoZl5uifCs5IMsz7rQ1_lEfp-VZskWGMoDkv3-VNdH06ibK0xEPdpiV0gx?purpose=fullsize)

* Open Apache NetBeans.

* Click File.

* Select Open Project.

* Locate your extracted `JavaPOS_XAMPP` folder.

* Select the folder.

* Click Open Project.

Wait for NetBeans to load the project.

Expected result

You should see `JavaPOS_XAMPP` under the Projects panel.

Step 8. Check the Java files

Expand the project and locate the `Source Packages` section.

Your project should have these packages:

![java - How to generate .class files in Netbeans - Stack Overflow](https://images.openai.com/static-rsc-4/BGjpALtKXFZY9Xtsu4TPO9l4vJegzaXc6DgICdjb8lnTkreeuu0cEkmYdh-hkypR1Ymc72HNa__OaCVQcic08szrvI-Y6oYY5EmRBDommheer9nO8wMSOR4msx9ilUILaitBKG_uhjW_KZNT1x5ay5LpXPe0XxoX7R0fDM79rSfQ01E7KBto1hxiW5MzdLNZ?purpose=fullsize)

| Package | Purpose               |
| ------- | --------------------- |
| config  | Database connection   |
| dao     | Database operations   |
| model   | Data models           |
| ui      | POS screens and forms |
| util    | Utility functions     |

You should also see `Main.java`, which starts the login screen.

PART 5: Configure MySQL Connector/J

Step 9. Check the MySQL Connector

Your uploaded project already includes the MySQL Connector/J driver.

Its location is:

`lib/mysql-connector-j-26.10.0/mysql-connector-j-26.10.0.jar`

This driver allows Java to communicate with your MySQL database.

![java - Using Netbeans 8.0.2 and want to use org.apache.commons.io.FileUtils; how? - Stack Overflow](https://images.openai.com/static-rsc-4/t3NpVFKflin8W36oYmwTk_83jMXeFv3jMfAwVaYFNX5X4lJsRs_lSBKTqyXIseZ0LQM7AbPLaK8-Hulj7A1pBwDfQP-jiq0LhgAqZNwOiJvfUmvo3IqYp_cXnuHGgrqn-_zP3wp5tgmwSUBKz1Q29erqrrM_ULz9xwhLd3H0Z5JMavqbbFJyD_dDg0m6NSnT?purpose=fullsize)

To check it:

* Expand `JavaPOS_XAMPP`.

* Find Libraries.

* Expand Libraries.

* Check whether MySQL Connector/J is listed.

If it is already listed, you do not need to add it again.

If it is missing:

* Right-click Libraries.

* Select Add JAR/Folder.

* Open your `JavaPOS_XAMPP` folder.

* Open `lib`.

* Select `mysql-connector-j-26.10.0.jar`.

* Click Open.

PART 6: Check the Database Connection

Step 10. Open DBConnection.java

In NetBeans:

* Expand Source Packages.

* Open the `config` package.

* Double-click `DBConnection.java`.

Your uploaded project uses this configuration:

```java

private static final String URL =
    "jdbc:mysql://localhost:3306/javapos?useSSL=false&serverTimezone=UTC";

private static final String USER = "root";
private static final String PASSWORD = "";
```

Explanation:

| Code      | Meaning              |
| --------- | -------------------- |
| localhost | Your computer        |
| 3306      | MySQL port           |
| javapos   | Database name        |
| root      | MySQL username       |
| ""        | Blank MySQL password |

Important: The blank password works with the default XAMPP configuration. If you configured a MySQL password, change the Java password to match it.

Do not change the database name unless you also change the database configuration in phpMyAdmin.

PART 7: Run the Java POS System

Step 11. Build the project

![How to Build a Fat JAR using NetBeans IDE](https://images.openai.com/static-rsc-4/N_Hwe-qtiQyNONjCBV3e6cqpnfOIlL00AHM0EroLY692nsxAIO55K0bfKhbQtFipkrw93EF0Jg9bexVimn3IE96gY1moH-uZBP2opG_ol8xrlIeAzdiwveTyq5N00--7QtI0jxRudWohJWvsimcavF3klNIn4NLxDDeCzgMMK4PLEAns74Q4mTmiiyd7Y1Wz?purpose=fullsize)

* Right-click `JavaPOS_XAMPP`.

* Select Clean and Build.

* Wait for NetBeans to finish compiling.

* Check the Output window.

If successful, NetBeans should display:

`BUILD SUCCESSFUL`

Step 12. Run the project

![NetBeans](https://images.openai.com/static-rsc-4/4wHlhEvICDaCpcgidFE4iBMIEWjukuLpnn7i1FDvq2b3UVBk9DUyPtinJB74hd9dFKHCAML5OdyjG7BqYHhtyImxRKEgBmycVMjoj9Ngu58wf7BKR75ysNrYUxfIhuQ5rAUhD_SD0U_ZGw9MIQ3BYdYN57jRCW-n7weE2p0eaOHf5qS6AC0mjJAursxV9MUt?purpose=fullsize)

You can run it in two ways:

* Press F6 on your keyboard.

* Right-click the project and select Run.

NetBeans will execute `Main.java`, which opens the Java POS Login Form.

PART 8: Login to the POS System

![GitHub - SanchaiAhilan/Supermarket-Billing-system: A Java application where the Seller can add products under categories, Admin can add manage and the Customer's Bill is printed as PDF, done with NetBeans and Apache Derby](https://images.openai.com/static-rsc-4/NKb9Hfg_e2yqFY5jtoz62-cYlY6N2bdBEKMK_IPz3pS9X5TyXpHCDm_hF5_Hfj2ICl3cs_FxlTHpXZ7rbtrOWmO7EOlAQCdoNbszPreJy-_WtcX36GVdg-8r9awer2neZQGY86Hx5Nr9w5eu19Smibof7xuBdy-fCeIPzqWzUBnUS3CfJ-4SPH5C1TsYZb81?purpose=fullsize)

Your database already contains two sample accounts.

Administrator account

Username

admin

 Copy

Password

admin123

 Copy

Cashier account

Username

cashier

 Copy

Password

cashier123

 Copy

* Enter your username.

* Enter your password.

* Click LOGIN.

* The system should open the main POS dashboard.

These are sample testing credentials included in your SQL file.

PART 9: Test the POS System

After logging in, test the different features of the application.

![Develop point of sale pos or inventory management system in java by Azeemulhassa891 | Fiverr](https://images.openai.com/static-rsc-4/4BcToCgbu2b-zc2EwwvAdd6heaAsafX0VyPAo60_KfnZwNQYy6kBSK9UROLLSMGcWnn_7ZRe1dtC7LD2CilpuiHcGhdXoZ2RhVD5Isvohg3HCUnkrM6MMkIiwfmzBv8EknsS8WM64qkLbVffoQc0RnCtJwSpCOgsRNIAHkjGTesO2eDO6p2wZ_Pyq-M8-sak?purpose=fullsize)

![GitHub - danyahscript/Billing: Billing is a Supermarket Billing System written with Object-Oriented-Programming(OOP) and Java Database Connectivity(JDBC) including GUIs · GitHub](https://images.openai.com/static-rsc-4/RT-sLbFIb5dZxIwiha-2lVuFuJCqVVDUshFym77OLggU55asRLpLhsScmZSy9B6A6HjAHQcGJRvohJvhZ_Q5rdW71s6abAiW4lxeELxCgi7ugSfQp53NYjMzXEa0PaitIJifkV_dcWC23Xtec7MpTNwnajMD1H4-VMYt2j6KQgiLciF8W5osqJRowr6d8C21?purpose=fullsize)

![Java POS inventory management system - Dapp Code's Ko-fi Shop](https://images.openai.com/static-rsc-4/QTfkaWCT_Xp6l63Sy52-qt1ZrwNXQzrGmY85P9x-Z_cS1CnmiY4SWF-iPflnfTin5fVeTe4WMv3G-TJBnXnJj990DQfSD75byw9SabHXFbEV7B_-kX44rrSRFW81UH9x7j2EqS9ucDxW9u9s8faqiTW6MMZ6RGi2NKi3yivFL7XC24FLW1UN3dvvZuA0vdL9?purpose=fullsize)

Your project includes the following screens:

| Feature      | Function                       |
| ------------ | ------------------------------ |
| Main Form    | Main dashboard of the POS      |
| Product Form | Add and manage products        |
| POS Form     | Process customer purchases     |
| Sales Report | View recorded sales            |
| Login Form   | Authenticate admin and cashier |

Sample products already included in your database:

| Product         | Price   | Stock |
| --------------- | ------- | ----- |
| Notebook        | ₱45.00  | 50    |
| Ballpen         | ₱15.00  | 100   |
| USB Flash Drive | ₱350.00 | 25    |

Try adding a product, processing a test sale, and checking whether the transaction appears in the sales report.

PART 10: Troubleshooting Common Errors

Here are some problems you might encounter during installation.

| Error                      | Possible solution                                     |
| -------------------------- | ----------------------------------------------------- |
| MySQL won't start          | Check whether another application is using port 3306. |
| Cannot connect to database | Check whether XAMPP MySQL is running.                 |
| Unknown database javapos   | Import javapos.sql again if the database is missing.  |
| No suitable driver         | Check that MySQL Connector/J is added to Libraries.   |
| Invalid login              | Check your username and password.                     |
| Project build failed       | Check the JDK version and project libraries.          |
| Port 3306 connection error | Verify the MySQL port in XAMPP and DBConnection.java. |

Important reminder: Import the SQL file only once for a fresh installation. Importing it again can cause duplicate username errors because the sample accounts already exist.

Overall Installation Flowchart

This is the complete process from installation to running your Java POS system.

START

Install XAMPP

Apache and MySQL

Extract JavaPOS_XAMPP.zip

Open phpMyAdmin

Import javapos.sql

Create database and tables

Open JavaPOS_XAMPP in NetBeans

Check MySQL Connector/J

Clean and Build Project

Run Java POS System (F6)

Login and Use POS System

END

Final Checklist

Installation progress

11/11 completed

Install XAMPP

Start Apache and MySQL

Extract JavaPOS_XAMPP.zip

Open localhost/phpmyadmin

Import javapos.sql

Verify the javapos database and four tables

Open JavaPOS_XAMPP in NetBeans

Check MySQL Connector/J

Clean and Build the project

Run the project using F6

Log in using the sample admin account

My recommendation: Follow the steps in order. The most important parts are importing the SQL database correctly and making sure Java can connect to MySQL.
