I'm (obviously) not a Java developer, but the concept of namespacing there sounds neat to me - that's why I leaned the used namespaces to that pattern.

Base namespace is therefore 'NET.efilnukefesin.' - sub namespaces follow the following pattern:
- NET.efilnukefesin.BaseClasses: existential base classes like a base test class
- NET.efilnukefesin.Contracts: Interfaces for the Implementations
- NET.efilnukefesin.Extensions: either C# Extension Methods or Commands and stuff for WPF
- NET.efilnukefesin.Helpers: some generic helpers, like Math Helper classes or Reflection sort of helpers
- NET.efilnukefesin.Implementations: the interface implementations, like an IoC Manager class ;-)
- NET.efilnukefesin.Tests: Tests of some of the above - feel free to contribute ;-)