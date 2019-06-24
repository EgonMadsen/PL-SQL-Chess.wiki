#  Welcome to the PL-SQL-Chess wiki!

Here You can read about and download the (to my knowledge) first and only Chess Engine coded in Oracle pl/sql language.

### TECHNICAL (Oracle PL/SQL)
 PL/SQL is a quite restricted and slow language, not the perfect choice for a Chess Engine.
 If You want top strength, don't use PL-PIG-Chess, but go for Stockfish, one of the strongest Chess Engines.

 Fair Performance is reached by intensive use of VARRAYS, SIMPLE_INTEGER and INLINE'able SET operators. 
 And by NOT using SQL features. By using Compile Native and Optimizer level even more speed is reachable.
 But still more than 200 times slower than more traditional languages like Modula2 or C.

### TECHNICAL (Chess)
 - Opening books
 - Static evaluation
 - quiescence deepening minimax algorithm with alpha/beta cut-off and sort for better pruning
 - Q-search (deeper selective search on killer-moves like check)
 - Leaf evaluation
 - Single CPU only
 - Supports 5 levels (from few seconds to several minutes pr move).
 - Rating: up to 1600
 - FEN and EPD is supported.  
 - primitive text-based interface included for playing and executing different test-suites, like:
    bkTest, ColditzTest, ReinfeldTest and many other test-suites.

### Required:
Access to a Oracle database (did You know, you can get one for free!)
Access to create pls/sql packages on the database
Access to execute pls/sql packages on the database
Knowledge about Oracle databases
    
### HISTORY
 Migrated from the Engine of PIGbase4 v2.8, I coded with M2Amiga Modula-2 v4.2 (in the mid 90ties).
![Screendump of Pigbase4](https://ibb.co/mtWktT4)
### FUTURE
 I'm working on a new version with some more stuff:
 - support of polyglot format (opening books)
 - support of pgn format
 - enhanced (automated) self-test and debugging framework
 - a bit stronger

And maybe one day I'll make a Oracle APEX based graphical interface.


