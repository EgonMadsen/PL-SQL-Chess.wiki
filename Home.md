#  Welcome to the PL-SQL-Chess wiki.
***


Here You can read about and download the (to my knowledge) first and only Chess Engine coded in the ORACLE pl/sql language.

### TECHNICAL (Oracle PL/SQL)
 PL/SQL is a really good and fast language when used with ORACLE SQL as it is made for.
 For a Chess Engine, PL/SQL is a quite restricted and slow language though, not the perfect choice.
 If You want top strength, don't use PL-PIG-Chess, but go for Stockfish, one of the strongest Chess Engines.

 Fair Performance is reached by intensive use of VARRAYS, SIMPLE_INTEGER and INLINE'able SET operators. 
 And by NOT using SQL features. By using Compile Native and Optimizer level even more speed is reachable.
 But still more than 100 times slower than more traditional compiled languages like Modula2 or C.

 My wishes to PL/SQL would be more datatypes: 1 bit integer (SIMPLE_BOOLEAN), 8 bit integer (SIMPLE_BYTE) , 64 bit integer datatype (SIMPLE_LONGINT) and static arrays of SIMPLE datatypes (including RAW). A real CAST.  

### TECHNICAL (Chess)
 - Opening books (Polyglot supported)
 - Static evaluation (inaccurate, but fast method)
 - quiescence deepening minimax algorithm with alpha/beta cut-off and sort for better pruning
 - Q-search (deeper selective search on killer-moves like check)
 - Leaf evaluation (with static deepening, inaccurate, but fast method)
 - Single CPU only
 - Supports 5 levels (from few seconds to several minutes pr move).
 - Rating: up to 1600
 - FEN and EPD is supported (standard formats for positions).   
 - primitive text-based interface included for playing and executing different test-suites, like:
    bkTest, ColditzTest, ReinfeldTest and many other test-suites.
 - Full working web GUI included. including two piecesets.

### Required:
 - Access to a Oracle database (did You know, you can get one for free!)
 - Access to create pls/sql packages on the database
 - Access to execute pls/sql packages on the database
 - The GUI needs a web-server using mod_plsql.
 - Knowledge about Oracle databases (would be nice if you are Oracle DBA og developer)
    
### HISTORY
 Migrated from the Engine of PIGbase4 v2.8, I coded with M2Amiga Modula-2 v4.2 (in the mid 90ties).
  
 November 2019: A new improved version 0.95, now with a GUI:
 - a bit stronger
 - speed is doubled
 - support of pgn format.
 - tree-time repetition detect.
 - transposition table
 - support of polyglot format (opening books)
 - enhanced (automated) self-test and debugging framework
 - Two different sets of graphics (including piecesets), released for free use in any way. 
 - New web GUI based on PL/SQL using HTML, JAVASCRIPT and CANVAS. 
 You find this new version under 'Releases' in GitHub.

### References
 - [DEMO (if you are lucky, its online)](https://u-selfservice.ku.dk/selv/pls/PL_PIG_CHS_GUI.pl_chess)
 - [Screendump, graphics set Orange style](https://github.com/EgonMadsen/PL-SQL-Chess/releases/download/v0.95/Screendump1.png) ([All gfx in .png format](https://github.com/EgonMadsen/PL-SQL-Chess/tree/master/img/png6464-Std))
 - [Screendump, graphics set Gray style](https://github.com/EgonMadsen/PL-SQL-Chess/releases/download/v0.95/Screendump2.png) ([All gfx in .png format](https://github.com/EgonMadsen/PL-SQL-Chess/tree/master/img/png9696-Skak))
 - [The original postscript type 1 font SKAK](https://github.com/EgonMadsen/PL-SQL-Chess/tree/master/FontSKAK)

***

### Future
I now have made a working PL/SQL Chess Engine and a PL/SQL based web-GUI. That was my ambition, so
for now, v0.95 is expected to be the final version from me.   