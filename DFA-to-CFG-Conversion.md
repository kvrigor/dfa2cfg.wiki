***********************DETERMINISTIC FINITE AUTOMATA (DFA)***********************

Is a finite-state machine that accepts and rejects strings of symbols and only produces a unique computation of the automaton for each input string.
A deterministic finite automaton is a 5-tuple, (Q, Σ, δ, q0, F) where:

    1. Q is a finite set of states,
    2. Σ is a finite set of input symbols called the alphabet,
    3. δ is a transition function for Q x Σ → Q,
    4. q0 ∈ Q is an initial state, and
    5. F ⊆ Q is a set of accept states.

Graphical Representation of a DFA
A DFA is represented by state diagrams

    1. Vertices represent states
    2. Edges with input alphabets are transitions.
    3. A state with an empty incoming edges is the initial state.
    4. Final state is indicated by double circles.


***********************CONTEXT-FREE GRAMMARS (CFG)*********************** 

Is a grammar that consists of a collection of substitution rules, also called productions. Each line in the grammar is comprised of a symbol and a string separated by an arrow. The symbol is called variable. The string consists of variables and other symbol called terminals. The variable symbols often are represented by capital letters. The terminals are analogous to the input alphabet and often are represented by lowercase letters, numbers, or special symbol. One variable is designated as the start variable.

A context-free grammar is a 4-tuple (V, Σ, R, S) where:

      1. V is a finite set of strings called variables,
      2. Σ is a finite set of strings, disjoint from V, called terminals.
      3. R is a finite set of rules, with each rule being a variable and a string of variables and terminals, and
      4. S ∈ V is the start variable.

***********************DFA TO CFG CONVERSION***********************

A CFG is a 4-tuple, as discussed above, so, in order to convert from DFA to CFG, we should determine and create all the 4-tuples through the following steps:

    1. For each state Q in the DFA, we make a variable V in the CFG.
    2. For each transition function Q x Σ → Q in DFA, we add a rule R in the CFG
    3. For each accept state F ⊆ Q in DFA, we add a rule R → ε.
    4. 

A sample DFA to CFG conversion is shown in the image below:

![](C:\Users\charissa.reyes\Desktop\test.png)