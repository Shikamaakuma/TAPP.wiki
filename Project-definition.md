# Project Definition

## Personas
To be done

## Context Scenario

## Roles
### Coach

## Use Cases

### UC01: Run training session
__Scope:__ TAPP  
__Level:__ User Scope  
__Primary Actor:__ Coach  
__Stakeholder and Interets:__
- __Coach:__ Wants to have overview of the skills of his athletes and adjust them quickly

__Preconditions__: The coach has registered his team and added all skills and athletes. 
He defined a training session and the participants.  
__Success Guarantee__: The skills of the athletes are adjusted.
__Main Success Scenario:__
1. The system presents all athlete participating in the training.
2. The coach adjusts the order of the athletes if needed.
3. The coach selects the current skill.
4. The coach selects the current athlete.
5. The coach adjust the skill of an athlete.  
_The Coach repeats steps 3-5 when needed._
6. The coach ends the training session.
7. The system presents an overview of the training session.

__Extensions__
- __3-5.a The coach adds another participant.__
  1. The coach selects if he wants to add an existing or non-existing participant.
  2. The coach selects the participant or enters an new one.
  3. The system adds the new participant to the training session.

- __3-5.b The coach adds another skill.__
    1. The coach selects if he wants to add an existing or non-existing skill.
    2. The coach selects the skill or enters an new one.
    3. The system adds the new skill to the training session.

__Special Requirements__:
- The system synchronizes changes instantly for multiple coaches.

__Technology and Data Variations List:__
- __Frequency of Occurence:__ Most used

### UC02: Plan training session
The 


## Additional Requirements (FURPS+)
### Functionality
- A coach must be able to create, update or remove the participants in his team.

### Usability
- The user interface must be easy to use on a smartphone

### Relability
- The system must store the data on the device in case of no connection to the 
server and synchronize it later.

### Performance
- The system must synchronize the data during training session instantly.

### Supportability
- The application must support localization

### Other
