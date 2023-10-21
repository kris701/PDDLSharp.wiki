PDDLSharp includes a few tools, that can be found in the namespace `PDDLSharp.Toolkit`.

# State Space Simulator
There is a State Space Simulator included with PDDLSharp.
This is a simulator that is capable of simulating the state changes for each action execution.
If there are invalid arguments or type issues, the simulator will throw an exception.
```csharp
PDDLDecl declaration = new PDDLDecl(...);
IStateSpaceSimulator simulator = new StateSpaceSimulator(declaration);
simulator.Step("actionName", "obj1", "obj2");
```

# Plan Validator
There is a simple plan validator included in PDDLSharp.
It is capable of taking in a `ActionPlan` and a `PDDLDecl` and verify if the given plan is even possible or not.
```csharp
IErrorListener listener = new ErrorListener();
IParser<ActionPlan> parser = new FastDownwardPlanParser(listener);
ActionPlan plan = parser.Parse(new FileInfo("planFile"));

PDDLDecl declaration = new PDDLDecl(...);
IPlanValidator validator = new PlanValidator();
validator.Validate(plan, declaration);
```
The `Validate(...)` method returns true if the plan is valid, false otherwise.

# Mutex Detector
There is a simple predicate mutex detector included in PDDLSharp.
It is able to find simple action predicate mutexes.
You just give it a `PDDLDecl` and it will try and find mutex predicates in it:
```csharp
IErrorListener listener = new ErrorListener();
IParser<INode> parser = new PDDLParser(listener);
PDDLDecl decl = new PDDLDecl(...)

IMutexDetectors detector = new EffectBalanceMutexes();
var mutexes = detector.FindMutexes(decl);
```

# Static Predicate Detector
There is a simple static predicate detector included in PDDLSharp.
It is able to find predicates that are not ever set in action effects.
You just give it a `PDDLDecl` and it will try and find static predicates in it:
```csharp
IErrorListener listener = new ErrorListener();
IParser<INode> parser = new PDDLParser(listener);
PDDLDecl decl = new PDDLDecl(...)

IStaticPredicateDetectors detector = new SimpleStaticPredicateDetector();
var predicates = detector.FindStaticPredicates(decl);
```

# Predicate Grounder
There is a predicate grounder included in PDDLSharp.
It is able to take in a predicate, and instanciate it with all possible valid combinations of objects (and constants).
```csharp
PDDLDecl decl = new PDDLDecl(...)
IGrounder<PredicateExp> grounder = new PredicateGrounder(decl);
PredicateExp predicate = new PredicateExp(...);
List<PredicateExp> groundedPredicates = grounder.Ground(predicate);
```

# `IParametized` Grounder
Another grounder that is included is one that can ground `IParametized` nodes.
This is nodes such as `ActionDecl`, `ForAllExp`, `ExistsExp`, etc.
It takes in an `IParametized` node and makes grounded copies of it.
```csharp
PDDLDecl decl = new PDDLDecl(...)
IGrounder<IParametized> grounder = new ParametizedGrounder(decl);
ActionDecl action = new ActionDecl(...);
List<IParametized> groundedActions = grounder.Ground(action);
```

# Sequential Macro Generator
PDDLSharp also have a simple sequential macro generator. It can generate lifted macros based on reoccuring sequences in `ActionPlan`s
```csharp
PDDLDecl decl = new PDDLDecl(...)
IMacroGenerator<List<ActionPlan>> generator = new SequentialMacroGenerator(decl);
List<ActionPlan> plans = new List<ActionPlan>(...);
List<ActionDecl> macros = generator.FindMacros(plans);
```
