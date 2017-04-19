# Coarse Annotations 

- To pull from raw TextGrids (coarse annotation):

     /Applications/Praat.app/Contents/MacOS/Praat tgPull.praat 

- Make sure you set the TextGrid directory
- This will output into the current directory, with the name NW[M|F]###.txt which will need to be cleaned.

# Fine Annotations

- To pull from the raw TextGrids (fine annotation):

     python3 gridParse.py <TextGridDir> 

- This prints to stdout, and will also need to be cleaned.  

- TODO: Probably needs to be redone to remove * and the like. 

# Cleaning 

Cleaning removes voice quality annotation ( { ... } ), repetition markers ( (2x) ), stars (*), spurts that are not marked for stance or do not have any text, and normalizes stance (remove polarity, etc).

- To clean the coarse annotations:
     
     python3 cleanTextGridOutput.py <input file> 

- Prints to stdout     

 
