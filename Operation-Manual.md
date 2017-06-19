![](https://s-media-cache-ak0.pinimg.com/originals/21/da/f9/21daf95b873d0f0d493107579dc013fb.jpg)

DFA2CFG converter is a user friendly GUI that converts DFA to CFG. DFA will be created by user on the left of the GUI, upper right box will contain the list view for the DFA, while the lower right box will contain the CFG for the converted DFA.

Top of the GUI will show the toolbar functions that can be done in creating a DFA such as:

    1. Add State - adds states with state names starting with 'A', 'B', 'C',..., and so on;
    2. Delete State - select a state to be deleted;
    3. Start State - select a start state, when selected an empty incoming edge;
    4. Accept State - select an accept state, when selected, the state will have double circles;
    5. Connect 0/1 - select a state that will be the end of the edge, then select a different state that will be the pointer of the edge.
    6. Clear - to clear the screen

![](https://www.pinterest.com/offsite/?token=488-492&url=https%3A%2F%2Fs-media-cache-ak0.pinimg.com%2Foriginals%2F21%2Fda%2Ff9%2F21daf95b873d0f0d493107579dc013fb.jpg&pin=550424385698274306)


**SAMPLE DFA TO CFG**
Let's try creating a DFA that accepts a minimum of two 0's and let the GUI convert it to a context free grammar.
1. First, select add state function and click any blank space in the GUI to add in a state. The example below adds 'A', 'B', and 'C', as states.
Observe that the list view is also updated with the state names once each state is added.


2. Select Start State function and click any state that you want to be the start state. 'A' was selected as start state for the example below
Observe that an empty incoming edge is pointed into it and the list view will also show that 'A' 'IsStart = True'.


3. Select Accept State function and click any state that you want to be the accept state. 'C' was selected as the accept state for the example below.
Observe that state 'C' became a double circled state, this determines that this is the accept state. List view also show that 'C' 'IsAccept = True'.


4. Select Connect 0 function and first select the state that you want the edge to exit from, then select the next state that you want the edge to go to.
Observe that DFA list view state names, and CFG rules are updated with input 0.


5. Lastly, select Connect 1 function to add in edges for '1' alphabet. Same steps as what you did for Connect 0.
Observe that DFA list view state names, and CFG rules are updated with input 1. This is now the CFG for the DFA that we just created.
