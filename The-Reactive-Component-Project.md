The Reactive Component Project is an attempt to reduce the accidental complexity associated with developing 
reactive programs by adopting a new fundamental unit of computation:  the reactive component.

There are two kinds of programs: transformational programs and reactive programs.
A transformational program transforms a finite input into a finite output in a finite amount of time.
A compiler is a classic example of a transformational program as it reads in a source file, applies a number of checks and transformations, and writes an object file.
A reactive program is one that "has ongoing interactions with its environment."
Web browsers, web servers, databases, operating systems kernels, and embedded software are all reactive.

Reactive programs have three characteristics that set them apart from transformational programs.
1. Concurrency - Reactive programs recognize that there are other processes in the environment.
Similarly, a single reactive program may be performing a variety of tasks that overlap in time. 
2. Asynchrony - Reactive programs execute at their own speed and there is no global clock to synchronize the execution of all programs in the environment.
3. Non-determinism - The order of events in a reactive system does not have a fixed order.

Existing approaches to writing reactive programs are based on augmentations of the thread model that is used for transformational programs.
A thread is a program, a program counter, and storage.
The machine executes the instruction indicated by the program counter and then updates the program counter based on the control flow specified in the instruction.
The is how modern processors work.  This is the model made available by modern operating systems.  This is the model behind major programming languages like C, C++, and Java.

Concurrency is introduced by having multiple threads.
The thread may be in the same address space or another address space (process) which may reside on another machine.
Threads in the same address space typically communicate via shared memory which necessitates the introduction of atomicity primitives, e.g., mutexes and semaphores, that allow threads to coordinate reads and writes.
Threads in different address spaces communicate via I/O through the operating system.
Threads that want to communicate with a number of other threads in a timely fashion typically use something like select or poll and non-blocking I/O.
In the thread model, asynchrony is represented by interrupts at the physical level and signals at the process level.
Conventional wisdom says that if you are going to process a signal, it should do something extremely simple like setting a flag that will get checked later because the program could be in any state when the signal is received.
Thus, most developers avoid signals when possible.
Instead, asynchrony is buffered by the operating system and threads are expected to poll for external events.
To handle non-determinism, a thread must anticipate every possible sequence of events.

Using these adaptations to the thread model for reactive programs is tedious and error prone.
Embedding a call to lock or


While these adaptations "get the job done" (most of the time),It is my opinion that the adaptations made to the thread model for reactive programs lead to 



This often leads to subtle sequencing err 

# The Thread Model

The current fundamental unit of computation is the thread.
A thread consists of a program, a program counter, and storage containing state and/or values.
Computation is performed by executing the instruction indicated by the program counter, updating the storage, and then adjusting the program counter.
The program counter implicitly moves to the next instruction unless explicitly redirected through a control statement or expression.

The preceding description of the thread model applies to modern processors, operating systems, and programming languages.
At the machine level, the program corresponds to a sequence of machine instructions stored in RAM or RAM, the program counter is a register, and the storage consists of registers, RAM, and ROM.
Operating systems have the concept of a scheduler which is responsible for executing threads by mapping them to physical processors.
Programs written in assembly are literally a sequence of machine instructions and the notion of a flow of control is obvious.
In languages like C, C++, and Java, we speak of certain variables having such and such value and control moving from this line to that line.
Even in pure functional languages like Haskell, control is defined (lazy-evaluation) and storage is present (the values passed to and returned from functions).

The thread model excels for _transformational programs_.
This is not surprising since the very first programs were transformational programs.
A transformational program transforms a finite input into a finite output in a finite number of steps.
A compiler is a classic example since it reads a source file, applies a number of transformations and checks, and then writes a source file.
Programs and input used to be written on punched cards, loaded by an operator, executed, and the output printed on a line printer.
Advances in hardware eventually allowed the human operators to be replaced by a resident program called an operating system.

As observed by Wirth, a transformational program consists of algorithms and data structures.
Of interest here are the algorithms and how they are composed to form the complete program.
Algorithms are typically encoded in functions and methods.
Function/method call fits perfectly into the thread model as control flows into the called function and returns when the function returns.
In this way, complex functions can be built by calling simpler functions.
Transformational programs can be proven correct using techniques like Hoare triples, loop invariants, etc. 
However, most of time, we shoot for informal evidence of correctness based on testing.
Given appropriate programming discipline and organization, all of the functions can easily be tested with unit testing (because the program is in complete control of the current state and all inputs).
The entire program can be tested by comparing expected outputs to actual outputs (regression testing).

Transformational programs and the thread model assume (or try really hard to preserve the illusion) that there is only one thread of control.
When writing transformational programs, we don't worry about another agent modifying storage which means there is no need to worry about things like atomicity.
The tasks of input and output are under the control of the thread so we don't worry about asynchronously receiving input, etc.
Similarly, non-determinism is absent unless it is introduced through random numbers.
Transformational programs may used techniques from reactive programs (like multiple threads) but this is an optimization and not fundamental to the correctness of the program.

# Vision

# Roadmap

# Project Organization
* rccore - defines the reactive component model and programming language(s)
* rcu
* rcport
* rcos
* rcembedded
* rchard