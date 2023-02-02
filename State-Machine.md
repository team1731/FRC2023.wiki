TBD

## Core Classes/Interfaces

TBD

> ### StateMachine
> TBD
> 
> **Primary Interface**
> TBD
> * public StateMachine(String id, StateHandler stateHandler)
> * public void initialize(StateSequence selectedSequence)
> * public void startSequence()
> * public void interruptSequence()
> * public void transition(Input input, StateChangeResult result)
> * public void resolveWaitCondition(StateMachineWaitCondition waitCondition)
> * public void periodic()
> 
> **Subclassing**
> TBD
> * protected void initializationChecks()
> * protected abstract StateChangeRequest[] defineSequence(StateSequence selectedSequence)
> * protected abstract void handleFailureCondition(StateChangeResult result)
> * protected abstract void handleInvalidTransition()

> ### StateHandler
> TBD
> **Methods**

> ### StateChange
> TBD

> ### StateMachineCommand
> TBD


## Inputs, States, and Transitions

TBD

> ### Subsystem Interactions
> TBD

## Interaction Model

TBD



