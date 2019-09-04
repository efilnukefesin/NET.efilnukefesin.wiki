Welcome to the NET.efilnukefesin wiki!

This is the place where the explanation follows why the heck you should need another common methods library by somebody. This libraries have been created from my personal projects as a repository for commonly used stuff like commands in WPF, Dependency Injection Facades, and much more. 
Most projects are NET Standard, but some (regarding WPF) are on NET Framework to have the necessary links at hand.
I'm always glad for any comments and pull requests - you never learn enough!
Current version is always published to Nuget as well, as pre-release candidates:

Branch 'current' -> alpha

Branch 'develop' -> beta

Branch 'main' -> regular

I'm (obviously) not a Java developer, but the concept of namespacing there sounds neat to me - that's why I leaned the used namespaces to that pattern.

Base namespace is therefore 'NET.efilnukefesin.' - sub namespaces follow the following pattern:

- [NET.efilnukefesin.BaseClasses](./NET.efilnukefesin.BaseClasses.md): existential base classes like a base test class
- [NET.efilnukefesin.Contracts](./NET.efilnukefesin.Contracts.md): Interfaces for the Implementations
- [NET.efilnukefesin.Extensions](./NET.efilnukefesin.Extensions.md): either C# Extension Methods or Commands and stuff for WPF
- [NET.efilnukefesin.Helpers](./NET.efilnukefesin.Helpers.md): some generic helpers, like Math Helper classes or Reflection sort of helpers
- [NET.efilnukefesin.Implementations](./NET.efilnukefesin.Implementations.md): the interface implementations, like an IoC Manager class ;-)
- [NET.efilnukefesin.Tests](./NET.efilnukefesin.Tests.md): Tests of some of the above - feel free to contribute ;-)

These libraries try to follow one of the listed patterns:

- What you should use as base classes -> NET.efilnukefesin.BaseClasses
- Contracts and Implementations for IoC / Dependency Injection enabled Services -> NET.efilnukefesin.Contracts & NET.efilnukefesin.Implementations
- Extension classes for on the fly encoding of stuff -> NET.efilnukefesin.Extensions
- Helper Classes which I found useful -> NET.efilnukefesin.Helpers
- Examples and Tests -> NET.efilnukefesin.Tests