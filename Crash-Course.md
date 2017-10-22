Let's have a look at a simple table that just picks a fantastic-sounding place name from a ready-made list. This example has been condensed to just two entries to save space:


    {
	"name": "location table",
	"resultPattern": "{location}",
	"tables": [
		{
			"name": "location",
			"entries": [
				"Aorgareth",
				"Zambrastil"
			]
		}
	]
    }

(For a longer version of this table, see the nameLocation table in the Campaign Logger generator library.)

## All Those Brackets

Note how the generator starts and ends with curly brackets. The JSON format uses plenty of brackets, and all of open brackets must be matched by a similar closing bracket. Mismatched brackets are probably the most common reason for JSON errors, so pay attention to them.

However, the spacing and indentation of the brackets does not matter. The table would work even if it was written as a single line. It is just customary to use a more spacious layout that makes the text easier to read.

## name

The name property defines the name that is shown the Campaign Logger user interface. The name can consist of several words.

## resultPattern

The resultPattern property defines what the generator outputs. If a table name is included within {curly brackets}, that table is called (rolled on) and the random result is displayed on the place of the table name.

The resultPattern string can also contain static text, like this:

     "resultPattern": "You are in {nameLocation}.",

This could result in:

> You are in Zambrastil.


## tables

The tables property contains one or more tables that the generator may call.

The tables property consists of a list of tables, and the JSON syntax dictates that lists must begin and end with square brackets:

     "tables": [
         ]

But that is not all: every table in the list must begin and end with curly brackets.

And if there are several tables in the tables property, there must be commas between the curly brackets that surround each table. (But not after the last one.)

Each of the tables has the following properties:

* **name**: As already seen, the name property gives the table a name that can be used for calling that table and outputting the result.

* **entries**: The entries property contains a list of the results that this table can produce. Each entry must be enclosed in quotation marks. There must be commas between each entry. (But not after the last entry.)

And because the entries property is a list of individual entries, JSON again requires that the list of entries must be surrounded with square brackets:

     "entries": [
     ]

Each entry must be enclosed within quotes, and separated by commas (again, no comma after the last entry):

    "Aorgareth",
    "Zambrastil"

Entries can be strings from a single character to an entire paragraph of text.


## That's it!

That is all you need for creating basic tables that produce randomly picked results from lists.

Your next step could be experimenting with more complex resultPattern definitions that include several table calls. Something like:

    "resultPattern": "In a {location}, you encounter {monster} that is guarding {treasure}.",