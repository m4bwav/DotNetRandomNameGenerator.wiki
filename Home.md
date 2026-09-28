RandomNameGeneratorLibrary generates random people's names and US place names from Census lists, and the names of real stars. It is one NuGet package with no dependencies and no network calls, for any .NET from Framework 4.6.2 to .NET 10.

```
dotnet add package RandomNameGeneratorLibrary
```

```csharp
using RandomNameGeneratorLibrary;

var people = new PersonNameGenerator();
var places = new PlaceNameGenerator();
var stars = new StarNameGenerator();

Console.WriteLine(people.GenerateRandomFirstAndLastName()); // for example "Deneen Vanvolkinburg"
Console.WriteLine(places.GenerateRandomPlaceName());        // for example "Prophetstown"
Console.WriteLine(stars.GenerateRandomStarName());          // for example "Alpha Muscae"
```

## Pages

- [Getting started](Getting-Started): install it in a project, a script, F#, PowerShell or Unity, and make the first call.
- [API reference](API-Reference): every public type and member, with what it returns and throws.
- [Recipes](Recipes): seeded test data, dependency injection, distinct names, usernames, filtering the lists, bulk output, CSV files.
- [Reproducible names](Reproducible-Names): how seeds work, what stays the same across runtimes and versions, and how each method draws from `Random`.
- [Name lists and data sources](Name-Lists-and-Data-Sources): where the names come from, how many there are and what was done to them.
- [Versions and upgrading](Versions-and-Upgrading): every release, and what to expect when moving from 1.2.2.
- [FAQ](FAQ): repeated names on .NET Framework, odd names, gender odds, accents, size, thread safety.
- [Development](Development): building, the tests, the golden contract, rebuilding the lists and releasing.

## Elsewhere

- The [README](https://github.com/m4bwav/DotNetRandomNameGenerator#readme) has the full usage notes and a table of example output; nuget.org shows the same file.
- The [CHANGELOG](https://github.com/m4bwav/DotNetRandomNameGenerator/blob/master/CHANGELOG.md) lists every release since 1.2.2.
- The package page: https://www.nuget.org/packages/RandomNameGeneratorLibrary
- Try it without installing at https://www.markdavidrogers.com/tools, or through that site's MCP server tool `random_name`.
- Questions and bugs go to the [issues](https://github.com/m4bwav/DotNetRandomNameGenerator/issues).

The current version is 2.3.0 (2026-09-28). The library is MIT licensed; the IAU star names are Creative Commons Attribution, see [Name lists and data sources](Name-Lists-and-Data-Sources#licences-and-credit).
