
<p align="center">
    <img src="https://github.com/kris701/PDDLSharp/assets/22596587/6c7c3516-bb1e-4713-ad17-e2eaff67107b" width="200" height="200" />
</p>

[![Build and Publish](https://github.com/kris701/PDDLSharp/actions/workflows/dotnet-desktop.yml/badge.svg)](https://github.com/kris701/PDDLSharp/actions/workflows/dotnet-desktop.yml)
![Nuget](https://img.shields.io/nuget/v/PDDLSharp)
![Nuget](https://img.shields.io/nuget/dt/PDDLSharp)
![GitHub last commit (branch)](https://img.shields.io/github/last-commit/kris701/PDDLSharp/main)
![GitHub commit activity (branch)](https://img.shields.io/github/commit-activity/m/kris701/PDDLSharp)

Welcome to PDDLSharp!
This wiki serves to document how to use different parts of PDDLSharp.
If you encounter any problems, please make sure you have read through the wiki first. If you can still not find an answer, feel free to make an [issue](https://github.com/kris701/PDDLSharp/issues).

# How to install PDDLSharp?
There are a few ways to install PDDLSharp on.
You can either find it on [Nuget Package Manager](https://www.nuget.org/packages/PDDLSharp/), [GitHub Package Manager](https://github.com/kris701/PDDLSharp/pkgs/nuget/PDDLSharp) or simply download the source code and compile it yourself.

# How to use PDDLSharp?
All of PDDLSharp is a large class library that you can use whatever section of you need.
All of the project can be accessed through the common namespace `PDDLSharp.`.
Generally, most of the core components of PDDLSharp is based on an error listener, that can record several errors (such as warnings from the analyser) at the same time. It can be set to throw at a given level of error (e.g. throw if a warning or higher is given).
That said, you will find the general format of the components being as follows
```csharp
IErrorListener listener = new ErrorListener();
...
```
Since most of the components need a listener object given to them.

# Supported PDDL Requirements
PDDLSharp supports a large set of requirements, all the way up to PDDL 2.2:

- [x] STRIPS (`:strips`)
- [x] Typing (`:typing`)
- [x] Disjunctive Preconditions (`:disjunctive-preconditions`)
- [x] Equality (`:equality`)
- [x] Quantified Preconditions (`:quantified-preconditions`)
    - [x] Existential Preconditions (`:existential-preconditions`)
    - [x] Universal Preconditions (`:universal-preconditions`)
- [X] Conditional Effects (`:conditional-effects`)
- [X] Domain Axioms (`:domain-axioms`)
    - [ ] Subgoals Through Axioms (`:subgoals-through-axioms`)
    - [ ] Expression Evaluation (`:expression-evaluation`)
- [X] ADL (`:adl`)
- [X] Fluents (`:fluents`)
- [X] Durative Actions (`:durative-actions`)
    - [X] Durative Inequalities (`:durative-inequalities`)
    - [X] Continuous Effects (`:continuous-effects`)
- [X] Negative Preconditions (`:negative-preconditions`)
- [X] Derived Predicates (`:derived-predicates`)
- [X] Timed Initial Literals (`:timed-initial-literals`)
- [ ] Action Expansions (`:action-expansions`)
- [ ] Foreach Expansions (`:forach-expansions`)
- [ ] DAG Expansions (`:dag-expansions`)
- [ ] Safety Constraints (`:safety-constraints`)
- [ ] Open World (`:open-world`)
- [ ] True Negation (`:true-negation`)
- [ ] UCPOP (`:ucpop`)
- [ ] Constraints (`:constraints`)
- [ ] Preferences (`:preferences`)