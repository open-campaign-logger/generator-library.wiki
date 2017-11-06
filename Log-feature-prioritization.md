# Logger wishlist 

## Critical 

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

