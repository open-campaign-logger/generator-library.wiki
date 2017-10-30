This page contains a feature wishlist for the Campaign Logger generator roadmap. 


## Critical

Lack of the following functionality is stalling the development of generators that are planned to be released in the near future: 

* **Variable support**: Lacking variable support prevents creation of more advanced generators. 

    - **Preserving variable values in inter-file calls**: Make variables work between files so that the variable values are carried over when external tables from other files are used. So that I could set a value in one generator, call another generator, and could then read that variable value in the called generator. See: https://github.com/open-campaign-logger/generator-library/issues/18 

    - **Variable values specifying which table to call**: Another approach would be using a variable value as the name of the table to call. For example, I could start the generator by setting a theme. Let’s say the theme is randomized to be ”snake cult temple”. This would be stored in the ’theme’ variable. The generator would then use that variable value as the name of a table to call. 

## Nice to have 

The following issues are not essential, but would help to create more polished content: 

* More text formatting options. These would make the output more professional and make generators better suited for blogs. 


## Wishful thinking 

The following issues are something that could be useful directions to expand Campaign Logger later on, but there is no current need for them right now: 

