## Turing Machine Development Environment on an FPGA

Kyle Burge and Prasidh Arora
***

### Proof of System
https://youtu.be/GmdfgURZOWM

### Description of the Problem

The objective of the project was to implement an interactive Turing Machine Development Environment using an FPGA, LCD Display, and a PS/2 Keyboard. We wanted the final design to support editing the initial tape, inputting machine states and a final visual execution of the machine written by the user on the LCD Display. In order to make it simpler for the user, we wanted to use the PS/2 Keyboard for all editing functionality of the machine. In theory, our machine should be able to implement any algorithm designed for a Turing machine including a binary counter, adder, multiplier and much more. 

### Background Information

A Turing Machine has two main components: the tape (memory) and the read/write head pointer. The read/write head includes within it a description in the form of instructions of how the machine should function. The instructions are comprised of 5 important components:

1. Current State: This is the state the turing machine is currently in
2. Symbol Read: This is the symbol the turing machine can read from tape. This and the aforementioned Current State together decide what actions the Turing machine executes.
3. Write Symbol: This is the symbol the turing machine is to write to the tape.
4. Move Direction: This is the direction (left or right) the head pointer should move to.
5. Next State: This is the state the turing machine moves to after execution of the current instruction.


A simple Turing Machine is described below. 

* Note: The ‘_’ symbol represents a blank on the tape. ‘Halt’ is a special state within which the machine halts execution.

<table class="c9"><tbody><tr class="c10"><td class="c3" colspan="1" rowspan="1"><p class="c7 c5"><span class="c4">Current State</span></p></td><td class="c3" colspan="1" rowspan="1"><p class="c7 c5"><span class="c4">Symbol Read</span></p></td><td class="c3" colspan="1" rowspan="1"><p class="c5 c7"><span class="c4">Write Symbol</span></p></td><td class="c3" colspan="1" rowspan="1"><p class="c7 c5"><span class="c4">Move Direction</span></p></td><td class="c3" colspan="1" rowspan="1"><p class="c7 c5"><span class="c4">Next State</span></p></td></tr><tr class="c10"><td class="c3" colspan="1" rowspan="1"><p class="c7 c8"><span class="c4">0</span></p></td><td class="c3" colspan="1" rowspan="1"><p class="c7 c8"><span class="c4">_</span></p></td><td class="c3" colspan="1" rowspan="1"><p class="c7 c8"><span class="c4">1 </span></p></td><td class="c3" colspan="1" rowspan="1"><p class="c7 c8"><span class="c4">R</span></p></td><td class="c3" colspan="1" rowspan="1"><p class="c7 c8"><span class="c4">0</span></p></td></tr><tr class="c10"><td class="c3" colspan="1" rowspan="1"><p class="c7 c8"><span class="c4">0</span></p></td><td class="c3" colspan="1" rowspan="1"><p class="c7 c8"><span class="c4">#</span></p></td><td class="c3" colspan="1" rowspan="1"><p class="c7 c8"><span class="c4">#</span></p></td><td class="c3" colspan="1" rowspan="1"><p class="c7 c8"><span class="c4">L</span></p></td><td class="c3" colspan="1" rowspan="1"><p class="c7 c8"><span class="c4">Halt</span></p></td></tr></tbody></table>

This machine description with two states would fill the entire tape with ‘1’s until the machine reads the symbol ‘#’. With little more effort, one could design a binary counter with 6 states and even a binary adder.

### Description of the Design
Our design supports three main functions: editing the tape, editing the states, and executing the machine.


#### Choice: 
When our design begins execution, the user is presented with two choices: to edit the tape or to edit the states. The choice is done by entering “0” or “1” on the PS/2 Keyboard.

#### Machine Specification: 
The turing machine we designed supports 512 symbol locations on the tape, 255 general purpose programmable states (with 0xFF being the halt state) and 4 unique symbols (“0”, “1”, “#”, “ “ (blank)). In terms of entering states, the machine supports any hexadecimal value.

#### Tape Editing: 
In order to edit the tape on our machine, we can use “A” and “D” to traverse left and right respectively along the tape. Typing in the characters ‘0’, ‘1’, ‘3’, or ‘ ‘ write a “0”, “1”, “#” or “ “ (blank) on the tape respectively. In order to erase entered characters on the tape, one needs to simply overwrite the existing character with a blank using the symbol ‘ ‘. In order to know where on the tape you are writing to, there is a head pointer on the LCD underneath the tape. The final location of the pointer,  represented by a carrot (“^”), is the starting location of the Turing machine when it begins execution. This basically means your first state will start reading the character at that pointer.

#### State Editing: 
In order to support interactive machine programming, the state editing is divided into 5 sections as described in the background information:

1. Current State: The user enters an 8-bit hexadecimal value used to select the state to edit. In our machine example above, the user would enter the characters “00” to edit the first state.
2. Symbol Read: The user enters a character that represents one of the four supported symbols that will be read from the tape. (As a reminder, this is ‘0’, ‘1’, ‘3’, ‘ ‘)
3. Write Symbol: The user enters a character that represents one of the four supported symbols that will be written to the tape upon state execution.
4. Move Direction: The user types the character “A” or “D” to tell the machine to move left or right respectively upon state execution.
5. Next State: The user enters an 8-bit hexadecimal value used to select the state the machine will move into after state execution.

The editing sections above follow each other sequentially with a 1 second delay between each section in order for the user to read their entered value.

#### Execution: 
Once the user has entered all of the desired states and is prompted to enter the next state to edit, they may press the “Enter” key to tell the machine to execute.

#### Structure: 
The structure of our modules are best described by the following diagram. Each solid arrow represents a super module to sub module connection. The dotted line represents communication flow between the modules.

![alt text](https://github.com/firephyz/TuringMDE/blob/master/.wiki.d/structure.png "TuringMDE Structure")

Note: the timer module used for time delays is not mentioned on the diagram above but it used throughout almost every module

#### Editing Tape: 
The tape editing is first accomplished by first waiting for a key to be pressed. Depending on the input, the super module asserts various lines to instruct the turing machine to either move the head pointer or write a symbol to the tape which is represented in memory as an array.


#### Editing States: 
The super module sequentially moves through the five state editing sections explained above waiting for input by the user in order to move sections. At the end of the five sections, it uses all of the inputted data to ask the Turing machine module to edit one of its states.

#### Machine Execution: 
Once the user is done entering all of the desired states, the super module tells the turing machine to begin execution.

### Presentation of results

Our design has been able to successfully execute any turing machine that we enter. This includes a binary counter, binary adder and many simpler designs.

Since the entire basis of our project was mostly a proof of concept that one could implement a simple turing machine on an FPGA, the turing machine itself cannot be improved but our implementation and design can be, as described below. We could

1. Increase the number of symbols supported
2. Increase the tape size
3. Increase the number of states supported
4. Support a backspace to undo a typo
5. Allow support for extended keycodes in the keyboard module. This would mean the hashtag (shift + 3) and the arrow keys would be supported
6. Support Turing Machine downloading from a file on any I/O. This would mean that the user doesn’t have to sit through and enter each state individually. This would also mean that every time it is reset or the DE2-115 board is turned off, one would not have to re-enter the states.

Overall, our implementation of the super module’s finite state machine could certainly be cleaned up.

### Conclusion

In conclusion, our turing machine implemented using an LCD display and PS/2 keyboard was a complete success. Any design goal that was initially laid out was met and we have a fully functioning simple Turing Machine Development Environment (TMDE) on an FPGA.

This document describes the idea behind a simple turing machine, our implementation of the machine, methods through which it could be improved and an example of our design’s execution.

### Citation

Dr. John S. Loomis - LCD Module (http://www.johnloomis.org/digitallab/lcdlab/lcdlab3/lcdlab3.qdoc.html). Some edits were made to fit our needs.
