Welcome to the Fractanoos wiki!

Swift's property wrappers enable many useful features and one of it is the ability to put a dependent typing into the language without the need for writing many new adapter types. The rule is simple: The coupling is lower the - the developer is happier. Although this library is useful, there are limitations that stem from current limitations of the language, namely: the design of the property wrappers.
The biggest limitation I see is that wrappers cannot be applied to types (only values).

This library provides 5 entities at your disposal:
1. `@Unique` that can be used only once. A move-only value essentially
2. `@Constrained` which limits what values can go into variables. Think of it as of type predicate
3. `@Linear` which enforces the order of changes that happen to variable
4. `@Stateful` that takes a transition graph to enforce the correct transition. For example, to have an opened file, before changing it.
> The difference between linear and stateful is in that linear cheks values always consequently, whilst stateful can track the complex graph of transitions.
5. `@Function` that put constraints on incoming and outgoing values. New functions retain constraints.

The technique I can recommend is to use an interface to model the state as a variable of a type and then pair it with `@Linear`, `@Consrained` or `@Stateful`

There is also ability to model actors. But it is not working, because it causes DispatchQueue to crash (that happens not by my fault, believe me).