# Generator Wishlist 

This page contains a feature wishlist for the Campaign Logger generator road map. The feature suggestions are ordered starting from the most important and proceeding towards the most trivial. 


## Critical

Lack of the following functionality is stalling the development of generators that are planned to be released in the near future: 

* **Extended variable support**: Lacking variable support prevents creation of more advanced generators. These different approaches would work well together, but support for even one approach would help a lot. From the most crucial to the least important, my variable wishlist is as follows: 

    - **Preserving variable values in inter-file calls**: Make variables work between files so that the variable values are carried over when external tables from other files are used. So that I could set a value in one generator, call another generator, and could then read that variable value in the called generator. See: https://github.com/open-campaign-logger/generator-library/issues/18 

      One approach could be supporting both local (1 file only) and global (inter-file) variables. 

    - **Variable values specifying which table to call**: A variable value could be used as the name of the table (or subtable) to call (meaning that returned table call value like `{table call}` would be treated just as it was regular input), instead of just returning a string containing the table call syntax. 

      For example, I could start a dungeon generator by setting a motif. Let’s say the motif is randomized to be _snake cult temple_. This would be stored in the `motif` variable. The generator would then use that variable value as the name of a table to call. Something like: `The villain is {%motif%#villain}` and `There is a {%motif%#trap}`. (Never mind the wrong syntax.) And just to clarify, the `%motif%` tables would be separate JSON files containing cliched elements fitting the motif, such as the villain, types of traps, decor and atmosphere details, etc.

    - **Numerical valuables**: A variable type for numerical variables. These would enable some nice use cases, like character generators. 

      Some basic math operations (at least addition and subtracting) would allow table rolls to change the situation and for example number the rooms of a generated dungeon. 

    - **Evaluating numerical variables**: Testing the values of string and numerical valuables would allow decision-making and branching in the generators. For example if a character's `wealth` value is less than `3`, their clothing would be rolled from the `poor` table. 

      Similarly for strings, the generator could test for example if the value of the `species` variable is, say, `human` and if true, call the specified table. 

    - **Storing values into variables**: The value of a variables (both string and numerical) could be set based on table calls or dice rolls. Something like `{var:allyname}={random name}` or `{var:treasurevalue}={dice:10d100}`. Classic use cases would be character and treasure value generation. 

    - **Concatenating string variables**: Many of my generators contain terms that may not be familiar to the reader, or otherwise would benefit from a bit longer explanation. For now I have included the explanations in parenthesis (like this), but with longer generator output this can become cumbersome (as one might expect) especially if multiple explanations are included (in the same `resultPattern`) (like this).

      One solution is to use a footnote property that results requiring an explanation will write to. But in order to be useful, the system would need to be able to add to the already existing variable instead of overwriting it. concatenated strings could also be useful for example when generating lists of items or persons that could be later repeated in a different context.


## Nice to have 

The following issues are not essential, but would help to create more polished content: 

* **Post-processing for table results**: Currently the generator output can seem a bit unfinished, as there is not an automatic way to for example capitalize the result or add a suitable article when needed. Creating parallel versions of a table, with different capitalization, is not really a workable solution. See: https://github.com/open-campaign-logger/generator-library/issues/12

    - **Text case**: *UPPER CASE*, *Title Case*, *Sentence case*, *lower case*. 

    - **Articles**: *the*, *a(n)*. 

    - **Plural**: Just adding _s_ or _es_ should cover the vast majority of cases. An external natural language library (like [Compromise](http://compromise.cool/)) would probably be required to handle the special cases, if a close to perfect solution is wanted. 

    - **Genitive**: Appending either `’s` or `’` to the result, depending on if the last character is `s`. Here's a brief explanation from the MediaWiki-based random generator Abulafia: http://www.random-generator.com/index.php?title=Template:Possessive

* **More text formatting options**: These would make the output more professional and make generators better suited for integrating into blogs. See: https://github.com/open-campaign-logger/generator-library/issues/16 

  A really neat approach would be adding support for a limited subset of the plain old HTML formatting tags. Something like what the Stack Exchange forums support : https://meta.stackexchange.com/questions/1777/what-html-tags-are-allowed-on-stack-exchange-sites

    - **Headings and subheading**: Like HTML `H1`, `H2`, etc. tags. These would be great in generators producing more output, such as a dungeon generator. 

    - **Bullet-point lists**: Some generators (such as item and stat listings) would work best as bullet point lists instead of running text. 

    - **Different text sizes**: Especially stat blocks and footnotes would more useful if could be presented using a smaller text size. Similarly output summaries (ingresses) could use a bigger text size. Five text sizes would probably be enough (smallest, smaller, normal, bigger, biggest). 

    - **Horizontal line**: The HTML `<hr>` tag: <hr> This would be useful for separating sections from each other in long generator output. 

* **Non-repeated results**: A table call could use a special syntax to mark it non-repeatable. Then one random result would not be used again in the same `resultPattern`. (See the `selectUnique` and `consumableList` syntax in the [Perchance.org tutorial](https://perchance.org/tutorial) for examples of use cases.)

* **Modifiers to table rolls**: It could be useful to order table entries from "minor" to "major" - i.e. so that treasure tables, for example, would have the most common items first, and the most rare and valuable items last. This way it would be possible at a later stage to add modifiers to table "rolls". A modifier of, say, +10 would weigh the rarer end of the table and ensure that none of the cheapest trinkets would be generated. And vice versa for negative modifiers. (Minimum and maximum values should of course be capped to the lowest and highest values of the table, respectively.) See: https://github.com/open-campaign-logger/generator-library/issues/2 

* **Storing variables**: Storing a semi-permanent instance of the variables resulting from a table call (so that they can be reused in different contexts) could be really, really neat. For example usage, see the separately installable [createInstance](https://perchance.org/create-instance-plugin) plugin for Perchance. 


## Wishful thinking 

The following issues are something that could be useful directions to expand Campaign Logger later on, but there is no current need for them right now: 

* **User-selectable input values**: Some situations can take a completely random result, but sometimes it would be good to be able to direct the random output towards the current needs and conditions. These cases would benefit from the user being able to interactively specify parameters for the table (like choosing an entry from a drop down menu) instead of selecting from long list of differently named tables modified for slightly different purposes. 

  A simple example would be an inn generator. Before rolling on the table, the user could select the neighborhood (rich/poor/foreign district...), the size of the establishment, and maybe some other parameters as well. A typical use case could be something like the classic treasure table, where you first select the hoard type and then roll. Another example would be the user selecting the motif before rolling on a random dungeon generator. Instead of a list of different tables for different combinations of these parameters, all of the options could be handle by the same table, with different starting parameters selected. 

  Selecting parameters could be optional. If no parameters were specified, the table would use default parameter values (and if no defaults are specified, produce a completely random result with randomized parameters). 

  As an afterthought, a full-fledged form would be neat for creating characters - for example when populating a village. One could specify the climate, cultural background, wealth, principal trade, language and maybe some other cultural factors, decide how many inhabitants are needed and then generate all of them in one go. 

* **Partial reroll**: [TableSmith](http://www.mythosa.net/p/tablesmith.html) has a very handy and innovative feature: if the result is otherwise fine, but there is a single detail that does not fit well, one can click the less-than-perfect string to reroll just that one subresult, keeping the rest of the output intact. That would probably require a different way to present the output - instead of adding everything into a single result string, the result display would need to remember from which table each section was generated from. I'm not sure if that is feasible, but that's one thing I really like in TableSmith. See: https://github.com/open-campaign-logger/generator-library/issues/13 

  The user interface for this could be implemented also in a different way: by allowing the user to lock a result section that will stay unchanged when the table is rerolled. For an example, see this Perchance plugin: https://perchance.org/lockable-list-plugin-example-2#edit 

* **Table debugger**: There are many good tools for JSON syntax checking (I myself am using the free Atom editor with JSON extensions), but sometimes it would be nice to be able to check the sanity of the logic used in complex tables. Just some simple checks could go a long way:

    - **Calls to nonexistent tables**: Are there table calls with no corresponding tables found (currently this just prints out the `{table call}` as text and can sometimes be hard to spot). 

    - **Tables that are never called**: And the opposite could also be helpful: Are there tables that are never called? (Although these can be intentional too.) 

    - **Table of contents**: When analyzing a complex table, it would be useful to be able to produce a 'table of contents' listing all the tables in the generator. 

    - **Runtime debugger**: Some of the more cryptic errors could be easier to catch, if there was a way to dump all the current variable values when the generator is running. 

    This is of course a bit of a luxury feature and separate from the core Campaign Logger functionality, but would also make an easily outsourced task for a keen developer. 

* **Load button for generators**: The logger user interface could also have Load button for generators in addition to the text field for pasting the JSON lines? Selecting (multiple?) files from a Load dialog would be much faster than copying the file contents manually, one at a time. 

  (This would probably benefit from another way to remove an installed generator as well?)

* **Stylesheet support**: In some cases it would be nice to be able to associate a stylesheet with a generator, so that I could have control over the output formatting. There are some quite nice examples at Perchance.org: 

    - https://perchance.org/origin-of-species-template#edit 

    - https://perchance.org/newspaper-column-template#edit 

    - https://perchance.org/computer-terminal-template#edit 

    - https://perchance.org/big-typography-template 

* **Table converters**: Some gamers have invested years of work creating random tables using some of the previously available tools. If Campaign Logger offered a tool for converting these tables (at least partially) to the CL syntax, this would make it easier to transfer from old tools into CL. See: https://github.com/open-campaign-logger/generator-library/issues/3 

  Probably the most useful formats to support would be [TableSmith](http://www.mythosa.net/p/tablesmith.html), [Perchance](https://perchance.org/), [Abulafia](http://www.random-generator.com/) and [TableMaster](http://wintertreeredux.com/). For most generator software the basic syntax is quite simple, although some have advanced features (such as the TableSmith data sets and Perchance visual plugins) that would be hard if not impossible to bring in. But in most cases just converting basic tables would probably be enough. 

  One additional converter could be interactive: Let the user enter the table in a simple format and have the tool convert it into fullfledged JSON. See: https://plus.google.com/u/0/+EVesala/posts/ECjnPFLZSSM 


# Logger wishlist 

## Nice to have 

* **Linking external files**: It would be a big help for running games if a log entry could also contain a link to an external file, stored for example in a cloud service (like Dropbox, iCloud or Onedrive). Support also for locally stored files would be even greater! That way you could immediately find the right picture to show, or the sound effect or music to play for a location or an NPC. 

* **Tabbed log view**: The log user interface could have easily switchable tabs that would allow multiple views to the same log. There could be a separate tab (or a dialog) for browsing through all of the generators, plus an option to dynamically add your favorites to the sidebar of the main Campaign Logger tab. 

  Or failing that, perhaps direct links to notes that could be pinned into an easily modifiable list of favorites? (A bit like the favorites bar under the address field in many browsers.) 


## Wishful thinking 

* **Tooltip support**: Sometimes it would be nice to have the table include additional information without breaking the flow of the generated text. This could be done with text formatted as a footnote - a string that is not normally output, but contained in an [inline HTML element](https://www.w3schools.com/css/css_tooltip.asp) that is displayed only when one places the cursor on top of the associated text. The log entry running text could be descriptive and floating tooltips could contain game mechanics or additional info - just like traditional footnotes. 

  Simple use case: Some generators may use obscure words that would benefit from a translation. For example my Viking name generator uses Old Norse bynames. Currently I have enclosed the translation in parenthesis: Skarði ('Hare-lip'). But this gets cumbersome when repeated several times. 

  A more complex use case: An NPC generator could produce a lot of useful information (such as stats or other additional details) that is not always practical to show as a part of the running text description - especially if that information would be repeated multiple times. 

  Just to present a more concrete use case for tooltips, Perchance has recently implemented this functionality, and their [example table](https://perchance.org/tooltip-plugin-example) - damn it's nice... :) 

* **Shell integration**: One feature suggestion for the PC and Mac apps would be shell integration: When you have text selected and click the right mouse button, one popup menu option would be creating a Campaign Logger note. This would add a new log entry in the last opened/default campaign, containing the selected text. I could see that being handy when doing research for the campaign, or looking for inspiration. See: https://github.com/open-campaign-logger/generator-library/issues/23 


