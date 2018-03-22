Firstly:

- Everyone learns programming by messing around with example code.
- Everyone fixes code by googling error messages and reading stack overflow answers.
- Nobody (except [some livecoders](http://davesblog.fo.am/2012/11/mexican-livecoding-style/)) start completely from scratch, it's good to stand on other people's shoulders.
- Nobody really knows what their code will do until they run it (hence so many software updates).

Good practice:

- Work on **one thing at a time** (adding a feature one by one, check it works before moving on) and save the code a lot as backups, use version numbering in your file names like save points (version control like git is the best way to do this, but not required). This means when you break something you can go back to a previous version and either figure out what's changed or just try again from when it was last working.  
- Similarly, it can be good to work across multiple sketches, programs, circuits for different features, get them working well - then worry out how to combine them.
- Use 'functions' to split your code into understandable blocks you can reuse.
- Think carefully about what you call functions and variables, [it's been said](https://martinfowler.com/bliki/TwoHardThings.html) that one of the hardest things in programming is naming things (I've sat in a lot of meetings listening to arguments that were ultimately about this, rather than **how** things actually work).
- When you need to go beyond simple tests, check out 'state machines' as a way to organise the flow of your program. Draw these on paper first to figure out how user input and sensor data needs to be read, what needs to happen and when. The arrows between states are as important as the states themselves:

![](https://github.com/fo-am/bits-and-atoms-club/blob/master/code/statemachine.png)