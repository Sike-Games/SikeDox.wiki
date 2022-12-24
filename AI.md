# AI Implementation Overview

NPCs are controlled largely by a component: StateMachine_Ability

It contains a hierarchical state machine built on top of the unreal ability system to support interruptible delays and wait events

The state machine can have 1 active state and can transition between states

---

States can be implemented in 2 different ways.

States must be constructed and added to StateMachine_Ability Component, 
StateMachine_Ability contains an array called 'GlobalStatesToCreate', this instantiates a list of ability states which then may be transitioned to.

'GlobalStatesToCreate' is applied to every NPC, so only states that should be able to be entered from ANY NPC should go in here to save on RAM.

'StatesToCreate' exists for special states that only certain NPCs should need to access.

---

States can call TransitionToState on the owning component to change the active state.
Or they can call ExitState and the owning component will resolve what state should be activated next, but one state will
always be activated.

Transition objects may be built and setup inside the owning actor of the component

When a state exits without directly deciding which state to transition to, the state machine will look at the available outgoing edges from the previously active state and decide based on the transition criteria which one it will go to next. 
Transitions are first all evaluated and gathered together into a list, then they are sorted by priority and the one with the top priority will be chosen.



-

# How to set up AI tests