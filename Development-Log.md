###  September 25, 2019: 
Peyton and Ryan committed Rules.g4 which is a combination of Ryan's query commands and Peyton's parser rules for the database system.

###  September 27, 2019:
Sam and Eli committed the ANTLR4 generated files and Main.java which contains the main function.

Eli committed DBMS.java, MyRulesBaseListener.java, and Table.java. DBMS contains the templates for the functions needed to implement for our database. Table contains the template for the object to store table data in a way that is easy to output. MyRulesBaseListener is a template of the of the ANTLR4 generated RulesListener class that only contains functions we need to generate based off of the Rules.g4.

The full group worked together on the create command in MyRulesBaseListener.java. exitCreateCmd() is the function that gets called by the parser to create a new table.

Eli committed the insert command in MyRulesBaseListener.java. exitInsertCmd() is the function that gets called by the parser when the user wants to add entries into a table.

### September 28, 2019
Kelvin committed the implementation of the selectQry command and classes that relate to the condition arguments passed by the parser. selectQry() returns a table based on the conditionals given to it. The conditional arguments implemented include, <,<=,>,>=,=.

Ryan committed the implementation of the delete command. deleteCmd() removes entries from specified tables.

Nikolai committed the implementation of the show command. showTable() returns a String of the table name, the row names, and all the entries in the table by order of appearance.

Ryan committed a small function to output all of the tables in the database for checking the values in all tables.


