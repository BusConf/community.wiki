# What we have

Three applications that are somehow connected but have slightly different stacks:
* the largest application uses .NET/C#, angular.js, [Akka.NET](https://getakka.net/), model objects are mostly mutable
* an other application that interacts with the first one and uses .NET/C#, Angular (2+) with [RxJS](https://rxjs.dev/) and [NgRx](https://ngrx.io/), model objects are mostly immutable
* the smallest application uses .NET/C#, Akka.NET, Vue.js and mostly immutable model objects

# Patterns

## Side effects

We have our on `Result` (think `Either` Scala) and `Option` object that can be mapped on.
When we do for example queries or mutations in the database through a repository object most of the time we return a `Result` (so normally no exceptions should be thrown from a repository):
```
repository.InsertUser(user) // returns a Result with the updated user model
  .Map(user => repository.AddUserToGroup(user, group)
```
So in the exampe above we use the `Map` operation that should only be passed pure functions a function that does side effects.

In the discussion we came up with ideas like separating the description of the side effect and executing the side effect (like proposed in [Refactoring towards a transaction monad](https://gtrefs.github.io/code/refactoring-towards-a-transaction-monad/)) but that is not too easy we concluded because the project also uses the [Entity Framework](https://docs.microsoft.com/en-us/ef/#pivot=ef6x) (the old verison; not the new Core version).
So we settled on the view that it is kind of normal to have the pattern above in a C# project.

## Use of Akka.NET

We talked a bit about what Akka.NET is (a port of the Java/Scala actor framework Akka).
Overall Akka.NET is quite nice but testing can be hard.

## Angular frontend

As a "normal" Angular frontend it is not very function. But as encouraged by the Angular team we make use of RxJS observables. This is also fostered by the fact that we are using the redux implementation NgRx.

NgRx offers the so called effects for integrating side effects into the store mechanics (like [redux thunk](redux thunk) or [Redux-Saga](https://redux-saga.js.org/) for React) but using observables:
```
public class AnEffect {
  myEffect$ = createEffect(() => this.actions$.pipe(
    ofType('MyEffectType'),
    switchMap(() => this.httpClient.fetchData()),
    map(data => new DataArrivedAction(data))
    )
  );
}
```
This offers a nice functional way of processing data but as observables and the subtle differences of the available operations (like `combineLatest` vs. `withLatestFrom`) this also brings complexity.