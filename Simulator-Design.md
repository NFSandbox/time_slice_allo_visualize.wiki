# Simulator Base Design

We use `SimulatorBase` class to implement basic functionalities of a Time Slice Scheduling Simulator.

Three subclasses of `SimulatorBase` are implemented.

- `MFQSimulator `
- `PSSimulator`
- `SJFSimulator`

## Methods

### `simulate()`

Core function of Simulator. Will **finish the simulation step by step** using `Simulator.moveNext()`. And **generate a list of SimulatorSnapshot object** which will be used for visualization part.

### `moveNext()`

Mutate the state of Simulators using `getNextAlloc()` and `getNextTimeSlice()`.

Usually this method doesn't require an override in subclass unless you have custom logic.

### `getNextAlloc()` & `getNextTimeSlice(nextAlloc)`

- `getNextAlloc()` decides which process to received the next allocation of time slice.
- `getNextTimeSlice()` decides the length of the time slice allocated to the processes determined by `getNextAlloc()`

> Notice that `getNextTimeSlice()` will received the next allocation pcb as the parameter.

# PSSimulator & SJFSimulator

## Sort PCB List

These two simulators could both be categorized into Priority-Based Algorithm, with the only difference being the **criteria of the priority of different processes**.

When visualizing the process, we hope the **visualized processes list could be sorted by the relevant criteria**, for example, the required time of the processes in context of JSFSimulator. Also, we may want to put the **processes that not arrived yet or already finished to the end of the list**.

In the code, we use a class member function `sortPcbListInCurrentTimeContext()` to finish such sort. Since `currentTime` instance field is used while sorting, this function should be a member function and could NOT be static.

## `timeSlice` and `preemptive`

Time slice in these two Simulators are refers to the shortest schedulable time unit. Here, time slice is mainly used to decide the distance between two adjacent `SimulatorSnapshot`.

Preemptive refers to the **ability to interrupt the execution of current processes** when one or more **processes with higher priority have arrived**.

# MFQSimulator

## Time Slice In MFQSimulator

In `MFQSimulator`, the **`timeSlice` member field is only used to decide distance between simulator snapshots**. The **algorithm-related parameters** like number of feedback queues and the time slice of each queue **are set using `setMFQConfig()` function**.

## `switchImmediatelyAfterFinish`

This field decide if the Simulator could **immediately switch to new processes** when **previous process already finished** but the corresponding **time slice is not fully used up**.

For example, in 3rd queue with time slice of 4 unit of time, a processes is in this queue and be allocated with 4 units of time, however finished after only 2 units of time later. Now the allocated time slice is not used up yet, when `switchImmediatelyAfterFinish` set to `true`, simulator will ignore rest allocation and immediately find a new process to continue. Otherwise, CPU will be idle during this rest 2 units of time.