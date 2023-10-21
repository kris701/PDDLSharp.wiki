There is also a series of code generators, that can output the same formats as all the parser could parse in to begin with.
They all work the same way, where you simply give the required format (e.g. a `DomainDecl` object) and outputs it as a file or text.

# PDDL Code Generator
To generate PDDL code from a PDDL declaration:
```csharp
IErrorListener listener = new ErrorListener();
ICodeGenerator<INode> generator = new PDDLCodeGenerator(listener);
PDDLDecl decl = new PDDLDecl(...);
// If you want a "pretty" output, use:
// generator.Readable = true;
generator.Generate(decl.Domain, "domain.pddl");
generator.Generate(decl.Problem, "problem.pddl");
```

# Plan Code Generator
To generate a [Fast Downward](https://www.fast-downward.org/) plan from a `ActionPlan` declaration:
```csharp
IErrorListener listener = new ErrorListener();
ICodeGenerator<ActionPlan> generator = new FastDownwardPlanGenerator(listener);
ActionPlan plan = new ActionPlan(...);
generator.Generate(plan, "planFile");
```

# SAS Code Generator
To generate a [Fast Downward](https://www.fast-downward.org/) intermediate output from a `SASDecl` declaration:
```csharp
IErrorListener listener = new ErrorListener();
ICodeGenerator<ISASNode> generator = new SASCodeGenerator(listener);
SASDecl sas = new SASDecl(...);
generator.Generate(sas, "output.sas");
```