**DFA2CFG GUI**

DFA2CFG converter is a user friendly GUI that converts DFA to CFG. DFA will be created by user on the left of the GUI, upper right box will contain the list view for the DFA, while the lower right box will contain the CFG for the converted DFA.

Top of the GUI will show the toolbar functions that can be done in creating a DFA such as:

    1. Add State - adds states with state names starting with 'A', 'B', 'C',..., and so on;
    2. Delete State - select a state to be deleted;
    3. Start State - select a start state, when selected an empty incoming edge;
    4. Accept State - select an accept state, when selected, the state will have double circles;
    5. Connect 0/1 - select a state that will be the end of the edge, then select a different state that will be the pointer of the edge.
    6. Undo - to undo last move
    7. Clear - to clear the screen

![](https://d.img.vision/dfa2cfg/1_blank.jpg)

**SAMPLE DFA TO CFG**
Let's try creating a DFA that accepts a minimum of two 0's and let the GUI convert it to a context free grammar.
1. First, select add state function and click any blank space in the GUI to add in a state. The example below adds 'A', 'B', and 'C', as states.
Observe that the list view is also updated with the state names once each state is added. And start state is defaulted to 'A', you can change it later in step 2.
![](https://d.img.vision/dfa2cfg/2_states.jpg)

2. Select Start State function and click any state that you want to be the start state. 'A' was selected as start state for the example below
Observe that an empty incoming edge is pointed into it and the list view will also show that 'A' 'IsStart = True'.
![](https://d.img.vision/dfa2cfg/3_start.jpg)

3. Select Accept State function and click any state that you want to be the accept state. 'C' was selected as the accept state for the example below.
Observe that state 'C' became a double circled state, this determines that this is the accept state. List view also show that 'C' 'IsAccept = True'.
![](https://d.img.vision/dfa2cfg/4_accept.jpg)

4. Lastly Select Connect 0/1 function and first select the state that you want the edge to exit from, then select the next state that you want the edge to go to. Black colored edge denotes an edge with '0' alphabet, and blue for '1' alphabet.
Observe that DFA list view state names for each alphabet is also updated.
![](https://d.img.vision/dfa2cfg/4_connect.jpg)

5. Once you are done creating the DFA, the GUI is smart enough to know if it is a valid DFA, if valid, then list view on upper right will turn green color and its equivalent CFG will display on the lower right of the GUI, else, nothing will display and list view will show red color.
