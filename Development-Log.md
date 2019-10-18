Written by: Sam Atkinson

###  September 25, 2019: 
Peyton and Ryan committed Rules.g4 which is a combination of Ryan's query commands and Peyton's parser rules for the database system.

###  September 27, 2019:
Sam and Peyton committed the ANTLR4 generated files and Main.java which contains the main function.

Peyton committed DBMS.java, MyRulesBaseListener.java, and Table.java. DBMS contains the templates for the functions needed to implement for our database. Table contains the template for the object to store table data in a way that is easy to output. MyRulesBaseListener is a template of the of the ANTLR4 generated RulesListener class that only contains functions we need to generate based off of the Rules.g4.

The full group worked together on the create command in MyRulesBaseListener.java. exitCreateCmd() is the function that gets called by the parser to create a new table.

Peyton committed the insert command in MyRulesBaseListener.java. exitInsertCmd() is the function that gets called by the parser when the user wants to add entries into a table.

### September 28, 2019
Kelvin committed the implementation of the selectQry command and classes that relate to the condition arguments passed by the parser. selectQry() returns a table based on the conditionals given to it. The conditional arguments implemented include, <,<=,>,>=,=.

Ryan committed the implementation of the delete command. deleteCmd() removes entries from specified tables.

Nikolai committed the implementation of the show command. showTable() returns a String of the table name, the row names, and all the entries in the table by order of appearance.

Ryan committed a small function to output all of the tables in the database for checking the values in all tables.

Ryan, Peyton , Kelvin, and Nikolai implemented the query functions listed in the template.

### September 29, 2019
Ryan, Peyton , and Kelvin completed implementation of more parsing functions for algebraic operations.

Kelvin implements serialization for the project to simplify how we store our data.

Peyton committed the unitTesting function for testing the program based on a given input file.

### September 30, 2019
Ryan, Peyton, and Kelvin simplify and fix the existing code to make the code easier to understand and fix small errors with implementation of all the branches.

### October 1, 2019
Ryan implements the open, close, and write commands in MyRulesBaseListener.java

Sam and Peyton committed the update command that finds the entries specified and replaces them with the input entry.

### October 2, 2019
Nikolai committed his implementation of the natural join command for the query.

Kelvin finished his full implementation of the Conditional class.

Peyton implemented the exit command.

### October 3, 2019
Peyton merged all functioning branches into the master branch

### October 10, 2019
Peyton added a Data folder and the databaseparser to parse the JSON 

### October 11, 2019
Ryan committed the query() function and updated parser rules

### October 12, 2019
Peyton committed string sanitization for the JSON input

Sam started on a local implementation of the GUI

### October 14, 2019
Ryan committed the implementation of query 3

Kelvin committed the implementation of query 1 and 4

Sam committed the full implementation of the GUI with marked spots for query function implementation

Nikolai committed query 5 implementation

### October 15, 2019

Nikolai committed the query 2 implementation

### October 16, 2019

The whole team fixed each GUI query function call to return the correct output

Some formatting was done to the outputs to look nice

### October 18, 2019

####**FINISHED PROJECT 1 BABYYYYYYY WOOOOOOOOOOOOOOOOO**





