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

While concurrency is not intrinsic to transformational programs, it may be utilized to increase performance.



When writing a transformational program, there are number of strong assumptions




Notice the strong correspondence to 
expose physical processors The fundamental units of computation made available by operating systems are processes and/or threads which also match 



# A Tale of Two Programs

Suppose you (a programmer) are given the task of writing a program that takes a file (or group of files) as input, performs some kind of processing, and then writes a file (or group of files) as output.
As observed by Wirth, your program will consist of algorithms and data structures.
Regardless of the paradigm you choose (procedural, functional, object-oriented, etc.), you will encode algorithms using functions/methods and then call them in the appropriate place to achieve the desired effect.

As a programmer you have two principle concerns:  correctness and efficiency.
Since your program doesn't run on a space shuttle, you will demonstrate correctness through informal techniques such as regression testing, unit testing, etc.
In fact, you can test every function/method because there are no threads, timers, etc. with which to contend.
Efficiency comes through 



To understand 

A reactive program is "one that has ongoing interactions with its environment."
Web browsers, web servers, databases, smart phone apps, operating system kernels, and embedded software are all examples of reactive programs.
Reactive programs have certain characteristics that make them difficult to develop.


In general, reactive programs are difficult to write


# Transformational Programs

A transformational program is one that transforms a finite input into a finite output in a finite number of steps.
A compiler is a transformational program; it reads a source file, performs some transformations, and writes an object file.
The very first computer programs were transformational programs and the very first computers were designed to run transformational programs.
Thus, we (programmers) have been writing transformational programs for over 60 years and I would argue that we've become rather good at it.



The first computers were designed to 

# What are reactive programs and why are they difficult to develop?

A reactive programs is defined by "ongoing interactions with its environment."
Common examples of reactive programs include web browsers and clients, databases, operating system kernels, smart phone apps, and embedded software.
To understand the difficulties associated with developing reactive programs, it is instructive to consider another class of programs called transformational programs.

A transformational programs transforms a finite input into a finite output in a finite number of steps.
A compiler is a classic example of a transformational programs:  it reads a source file, it applies a number of transformations to the source the source file, and finally writes an object file.



# Manifesto

1. **There are two kinds of programs: transformational programs and reactive programs.**

Transformational programs transform a finite input into a finite output in a finite number of steps.
A compiler is a practical example of a transformational program since it transforms a source file into an object file.
Reactive programs are characterized by ongoing interactions with their environment.
Operating system kernels, databases, web servers, smart phone apps, and all embedded programs are examples of reactive programs.

Calls (functions/methods) are the primary means of composition as they allow complex transformations to be constructed from simpler transformations.
When writing a transformational program, one assumes that the thread performing the computation is the only agent in the system.


2. **The thread model pervades the computing infrastructure.**
3. **Adopting the thread model for reactive programs leads to systemic problems.**
4. **A different fundamental model is needed for reactive programs.**

# Reactive Components

1. The model used to develop reactive programs should be based on principled composition.
2. The model used to develop reactive programs must be encoded in a programming language.

# Vision

# Roadmap

# Project Organization
* rccore - defines the reactive component model and programming language(s)
* rcu
* rcport
* rcos
* rcembedded
* rchard