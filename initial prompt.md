I want to build a simple agent based model of how long a tour group takes to complete a tour.  There should be parameters for: 
- number of people in the tour group
- likelihood of someone in the tour wandering off
- time they wander off for
- standard tour time (with no wandering off)
Standard tour time can only continue if all people are together.
I want to explore how the total tour length (standard tour time + time waiting for people who have wandered off) changes with the first 3 parameters.  
Can you write a agent based simulation program to do this, storing the outputs in csv files to be analysed later.