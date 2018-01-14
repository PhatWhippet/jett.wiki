Welcome to the jett wiki!
This was the first version of a much bigger project that that creates VDP PDFs, I created this version in early 2015 and has been diluted from part of the larger software project (Global Reach)`` based on Node.JS, C# and Perl... this has been recently simplified further, including simplifying the SQL table structure and removing the original architecture, so it can be easily engineered as a blank canvas for people with external VDP requirements.

Many clients liked this solution as it didn't tie them to a CRM or other "off the shelf" solutions that they may become locked into, antiquated or surplus to requirement solutions.

Files include will are [create.sql] this is a simple table to be used as a starting data template for your project...

You can build on the SQL it by adding coords and margin and bleed... even N-Up to your project's datatable, or hardcode it where variable data's not required.
 
Set is  pretty straight forward ::: 
:: Install Strawberry Perl *** see CPAN Modules Dependencies ***

:: In SSMS run (CREATE.SQL)

:: Put Folders in top lever C drive

:: Set up SQL user rights

:: Edit *.pl files with IP Address - Username - Password - port

:: Set up ODBC

CPAN Modules Dependencies
You will have to install CPAN modules including 2d barcode matrix... you can find the modules in the source code or if you are feeling lazy install during runtime.

Create.SQL
This will create the data structure, you will need to create user and update source files accordingly

Runs on MongoDB, MySQL and SQL Server.
The version currently is for SQL Server but has ran in MongoDB and MySQL, over the next view months I will release the MongoDB and MySQL flavours.

Local Network Paths
Local network paths will need to be edited as required TTFs will need to be stored on local, they are set to embed

Set Up Ends
The C# Partner UI is not currently being deployed to Git
The C# Client UI is not currently being deployed to Git
The Node.JS partner world wide processor is not currently being deployed to Git