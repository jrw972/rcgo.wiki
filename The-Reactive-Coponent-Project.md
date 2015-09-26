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