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
1. The system presents all athletes participating in the training.
2. The coach adjusts the order of the athletes if needed.
3. The coach selects the current athlete.
4. The coach selects the current skill.
5. The coach adjusts the skill's level/progression for an athlete.  
_The Coach repeats steps 3-5 when needed._
6. The coach ends the training session.
7. The system presents an overview of the training session.

__Extensions__
- __3-5.a The coach adds another participant.__
  1. The coach selects if he wants to add an existing or non-existing participant.
  2. The coach selects the participant or enters a new one.
  3. The system adds the new participant to the training session.

- __3-5.b The coach adds another skill.__
    1. The coach selects if he wants to add an existing or non-existing skill.
    2. The coach selects the skill or enters an new one.
    3. The system adds the new skill to the training session.

- __8. The System allows for post-Training evaluation__
    1. The coach selects an athlete.
    2. The coach adjusts the progression on 0-all skills for this athlete.
    3. The coach leaves a comment to 0-all skills for this athlete.
    4. The coach leaves an overall comment to the athlete.  
    __The coach repeats steps 1-4 as often as needed.__

__Special Requirements__:
- The system synchronizes changes instantly for multiple coaches.

__Technology and Data Variations List:__
- __Frequency of Occurence:__ Most used

### UC02: Plan training session
The 

### UC03: View skills
__Scope:__ TAPP  
__Level:__ User Scope  
__Primary Actor:__ Coach  
__Stakeholder and Interets:__
- __Coach:__ Wants to have overview of the skills and be able to change existing or register new skills

__Preconditions__: The team has received a license

__Success Guarantee__: The skills are shown, added or changed.  
__Main Success Scenario:__
1. The system presents all default skills for this sport and all additionally registered skills.
2. The coach can choose to view or edit existing skills.
3. The coach can choose to add or remove a skill.  
_The coach repeats steps 2 & 3 as often as needed._

__Extensions__
- __2.a The coach views an existing skill.__
  1. The system presents the details to the selected skill. The details include:
      * The name of the skill
      * (optional) A closer description of the skill
      * All skills on which this one builds upon
      * All skills that build on this skill
- __2.b The coach edits an existing skill.__
  1. The system presents the details to the selected skill as in 2.a.
  2. The coach can edit the name and description of the skill.
  3. The coach can select or deselect skills from the list of all available skills on which this one builds upon.
  4. The coach can select or deselect skills from the list of all available skills  that build on this skill.
  _The coach repeats steps 1-4 if needed._
  5. The coach saves the changes.
  6. The system persists the changes.
- __3.a The coach views an existing skill.__
  1. The coach adds a new skill.
  2. The system presents a wizard to gather all info about the new skill (see 2.a -> details).
  3. the coach enters all info to the skill.
  4. the coach saves the new skill.
  5. the system persists the changes.
- __3.b The coach views an existing skill.__
  1. The coach removes a skill.
  2. The system presents a prompt whether the coach is certain to delete the skill.
  3. the coach confirms the prompt.
  4. the system persists the changes.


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
