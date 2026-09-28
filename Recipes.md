# Recipes

Working patterns, each with the output it gives. Where a seed is shown the output is exact, on every runtime; without one, it is an example.

## Seeded test data

A seeded generator gives the same names on every run, machine and runtime, so an assertion can name the value.

```csharp
[Fact]
public void GreetingUsesTheFullName()
{
    var people = new PersonNameGenerator(42);
    var name = people.GenerateRandomFirstAndLastName();   // always "Alisa Streets"

    Assert.Equal("Hello, Alisa Streets", Greeter.Greet(name));
}
```

Calling `GenerateRandomFirstName()` and then `GenerateRandomLastName()` on one generator gives the same two words as `GenerateRandomFirstAndLastName()`, because that method is the two calls in that order. A fixed seed per test class keeps a failing test reproducible; the [CHANGELOG](https://github.com/m4bwav/DotNetRandomNameGenerator/blob/master/CHANGELOG.md) says when a list change moves seeded names.

## Dependency injection

Register each generator once against its interface. ASP.NET Core runs on .NET 6 or later, where a default generator draws from `Random.Shared` and can be a singleton.

```csharp
builder.Services.AddSingleton<IPersonNameGenerator, PersonNameGenerator>();
builder.Services.AddSingleton<IPlaceNameGenerator, PlaceNameGenerator>();
builder.Services.AddSingleton<IStarNameGenerator, StarNameGenerator>();

var app = builder.Build();
app.MapGet("/name", (IPersonNameGenerator people) => people.GenerateRandomFirstAndLastName());
app.MapGet("/names/{count:int}", (int count, IPersonNameGenerator people) =>
    people.GenerateMultipleFirstAndLastNames(Math.Clamp(count, 0, 1000)));
app.Run();
```

Clamp the count. The list is allocated before any name is generated, so a caller asking for two billion names gets an `OutOfMemoryException`.

In tests, register a seeded generator, or mock the interface:

```csharp
services.AddSingleton<IPersonNameGenerator>(new PersonNameGenerator(42));
```

## Distinct names

Names repeat by chance (there are only 1,219 male first names). Collect into a `HashSet<string>` until it is full:

```csharp
var people = new PersonNameGenerator(1);
var lastNames = new HashSet<string>();
while (lastNames.Count < 5)
    lastNames.Add(people.GenerateRandomLastName());

// Mccaskey, Gerena, Antinoro, Rosazza, Bocklage
```

Ask for at most the size of the list, or the loop never ends. The sizes: 1,219 male first names, 4,275 female first names, 88,799 last names, 16,969 places, 3,716 named stars. For a large distinct sample, shuffle the list itself:

```csharp
var random = new Random(1);
var sample = PersonNameGenerator.LastNames.OrderBy(_ => random.Next()).Take(1000).ToList();
```

## One Random for everything

Give several generators one `Random` when one seed should drive a whole scene. Calls consume the sequence in order, so the interleaving is part of the result.

```csharp
var random = new Random(2026);
var people = new PersonNameGenerator(random);
var places = new PlaceNameGenerator(random);

for (var i = 0; i < 3; i++)
    Console.WriteLine($"{people.GenerateRandomFirstAndLastName()} from {places.GenerateRandomPlaceName()}");

// Kerry Marrello from La Plena comunidad
// Iris Velazques from Vanleer
// Bambi Neblock from Highland Beach
```

Swap in a `StarNameGenerator` for a space setting. The same seed then gives `Kerry Marrello of Zeta Trianguli Australis`.

## Usernames and email addresses

```csharp
var people = new PersonNameGenerator(99);
for (var i = 0; i < 3; i++)
{
    var first = people.GenerateRandomFirstName();
    var last = people.GenerateRandomLastName();
    Console.WriteLine($"{first} {last} -> {first.ToLowerInvariant()}.{last.ToLowerInvariant()}@example.com");
}

// Emmitt Diak -> emmitt.diak@example.com
// Nguyet Kistler -> nguyet.kistler@example.com
// Joel Pieroni -> joel.pieroni@example.com
```

Person names are ASCII with no spaces, so nothing needs escaping. Place names are different: 6,394 contain a space and 52 carry accents.

## Picking from the lists yourself

The static lists are read-only views of the data every generator uses. Filter them for a theme, then draw with your own `Random`.

```csharp
var mc = PersonNameGenerator.LastNames.Where(n => n.StartsWith("Mc")).ToList();   // 1,394 names
var random = new Random(3);
Console.WriteLine(string.Join(", ", Enumerable.Range(0, 3).Select(_ => mc[random.Next(mc.Count)])));

// Mcnees, Mcrorie, Mccraight
```

Some cuts to start from. 652 female and 251 male first names have four letters or fewer. 331 first names are on both the male and the female list. No last name is longer than 13 letters: 250 have exactly 13, `Hollingsworth` among them, and some of those look cut off at that length (`Christopherso`). The longest place names have 35 characters: `Chesapeake Ranch Estates-Drum Point` and `Leisure Village West-Pine Lake Park`. The lists are in Census order, most frequent first, so `LastNames.Take(500)` is the common surnames.

Copy a list before changing it. The properties return the library's own arrays typed as `IReadOnlyList<string>`; a cast to `string[]` followed by a write changes the names every generator in the process draws from.

## Bulk output

`GenerateMultiple...(n)` returns a `List<string>` of `n` names built in one go; the repository's tests cover counts up to 10,000. For a stream that stops when the consumer does, write an iterator:

```csharp
static IEnumerable<string> Names(IPersonNameGenerator people)
{
    while (true)
        yield return people.GenerateRandomFirstAndLastName();
}

foreach (var name in Names(people).Take(100_000))
    Process(name);
```

On .NET 6 and later one default generator can serve a `Parallel.For`. On .NET Framework make one generator per thread, for example with `ThreadLocal<PersonNameGenerator>`. A seeded generator never goes to more than one thread: `Random` is not thread-safe, and the order of calls would make the output unrepeatable anyway.

## A CSV of fake people

```csharp
var random = new Random(7);
var people = new PersonNameGenerator(random);
var places = new PlaceNameGenerator(random);

using var writer = new StreamWriter("people.csv", false, new UTF8Encoding(false));
writer.WriteLine("id,first_name,last_name,home_town");
for (var id = 1; id <= 1000; id++)
{
    var first = people.GenerateRandomFirstName();
    var last = people.GenerateRandomLastName();
    var town = places.GenerateRandomPlaceName();
    writer.WriteLine($"{id},{first},{last},\"{town}\"");
}
```

Write UTF-8 so the accented place names survive. Person names are letters only, so they need no quoting. The town is quoted because two place names contain a comma (`Islamorada, Village of Islands` and `Lynchburg, Moore County`) and 33 contain an apostrophe. No name on any list contains a double quotation mark.

## Mocking in a test

The interfaces have no state, so a hand-written stub is enough:

```csharp
sealed class FixedNames : IPlaceNameGenerator
{
    public string GenerateRandomPlaceName() => "Hoboken";
    public IEnumerable<string> GenerateMultiplePlaceNames(int numberOfNames) =>
        Enumerable.Repeat("Hoboken", numberOfNames);
}
```

Or a seeded real generator, which is usually simpler and still deterministic.
