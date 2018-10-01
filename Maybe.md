# Maybe
> Absence of a signal should never be used as a signal.
_- Julian Bigelow, 1947_

## Usage
### Using a Maybe
```cs
Maybe<Beer> beer = _beerApi.GetBeerById(123);
string msg = beer
    .Map(x => x.Name)
    .Map(x => x.ToUpper())
    .Map(x => $"Name: {X}")
    .Extract($"Unknown Beer");

// value is either "Name: FIXED GEAR" or "Unknown Beer"
```

### Creating a Maybe
```cs
// 1. Explicitly
var myValue = new Maybe<object>(obj);
var myNone = new Maybe<object>();

// 2. Extension
var myValue = NullReturningFunc(123).AsMaybe();
```

## Theory

In some languages, NULL is a safe value to use. The TypeScript compiler, for example, will not allow the use of props that might be null until a if-null branch is present. In SQL, NULL can be properly joined on without crashing. 

In C#, the crucial issue with null is that it lurks as the base type of all objects, while also being a crashing error when improperly handled, and the compiler doesn't (currently, by default) help you out at all.

```cs
// Why can this even happen?
object myObj = null;
var s = myObj.ToString(); //boom
```

APIs are often designed to cater to the happy path. This can result in APIs that are not explicit about their failure conditions. Consider this API for fetching beers.

Painful:
```cs
public interface IBeerAPI{
    Beer GetBeerById(int id);
}

public void PrintBeerName(int id){
    var beer = _beerApi.GetBeerById(id);
    Console.WriteLine($"This beer is named {beer.Name}"); //NullReferenceException!
}
```
Oops. We forgot to handle the case where that particular beer can't be found. Null was used as a signal (cannot find beer). An improved solution would be to say that a Beer may not actually be returned from that method -- in other words, a Maybe&lt;Beer&gt;.

Improved:
```cs
public interface IImprovedBeerAPI{
    Maybe<Beer> GetBeerById(int id);
}

public void PrintBeerName(int id){
    var beer = _beerApi.GetBeerById(id);
    var message = beer
        .Map(b => $"This beer is named {b.Name}")
        .Extract($"There's no beer with id {id}");
    Console.WriteLine(message);
}
```

Note that there is no property such as HasValue on a Maybe -- the only way to "check it" is to Map on it. This branch is only executed when the value exists: the if-not-null check is baked into our data structure. The Extract method forces the developer to make sure they have covered the if-null check.