PDDLSharp is equiped with a set of different parsers regarding planning. Each of the parsers work the same way, they can take in a file (or text) and parse it as specific node types.

# PDDL Parser
The PDDL Parser is the main part of PDDLSharp.
Its a fully fledged parser that can parser up to PDDL 2.2 files.
You can parse any of the `INode` types with this parser.

***

Example of how to parse a domain and problem file:
```csharp
IErrorListener listener = new ErrorListener();
IParser<INode> parser = new PDDLParser(listener);
PDDLDecl decl = new PDDLDecl(
    parser.ParseAs<DomainDecl>(new FileInfo("domain.pddl")),
    parser.ParseAs<ProblemDecl>(new FileInfo("problem.pddl"))
)
```

To parse a file as a specific PDDL object:
```csharp
IErrorListener listener = new ErrorListener();
IParser<INode> parser = new PDDLParser(listener);
ActionDecl decl = parser.ParseAs<ActionDecl>(new FileInfo("action-file.pddl"));
```

To analyse a domain/problem (Note, the analyser will also contextualise the PDDL declaration, if it have not been contextualised):
```csharp
IErrorListener listener = new ErrorListener();
IParser<INode> parser = new PDDLParser(listener);
IAnalyser analyser = new PDDLAnalyser(listener);
PDDLDecl decl = new PDDLDecl(
    parser.ParseAs<DomainDecl>(new FileInfo("domain.pddl")),
    parser.ParseAs<ProblemDecl>(new FileInfo("problem.pddl"))
)
analyser.Analyse(decl);
```

# Plan Parser
There is also a plan parser that can parse [Fast Downward](https://www.fast-downward.org/) output plans.
This format is a series of grounded action sequences, as well as a total plan cost in the end.

***

Example of how to parse a plan file:
```csharp
IErrorListener listener = new ErrorListener();
IParser<ActionPlan> parser = new FastDownwardPlanParser(listener);
ActionPlan plan = parser.Parse(new FileInfo("planFile.plan"));
```

# SAS Parser
There is also a SAS parser that can parse [Fast Downward](https://www.fast-downward.org/) intermediate output SAS format.
This format is a sort of fully grounded version of the lifted PDDL format.

***

Example of how to parse a SAS file:
```csharp
IErrorListener listener = new ErrorListener();
IParser<ISASNode> parser = new SASParser(listener);
SASDecl sas = parser.ParseAs<SASDecl>(new FileInfo("file.sas"));
```