## Module 06 - Promises and RxJS part 1

### Projects:
|     |     |
| --- | --- |
| [fun-with-promises](https://github.com/kobi2294/Course-062020-Yael-Angular/tree/master/Module%2006/fun-with-promises) | Introduction to promises in JS - Part 2|
| [fun-with-rxjs](https://github.com/kobi2294/Course-062020-Yael-Angular/tree/master/Module%2006/fun-with-rxjs) | Introduction to RxJS - Part 1|

### Introduction to Promises and Async Development
* Continue the topic of `Promises`
* We understood what `async` and `await` keywords do and how do they affect the compilation
* We understood that the `.then` method, and the `async` keywords, also create promises, out of other promises
* We saw how to ue `Promise.resolve` to create a promise that is already completed when it is created
* We saw how to use `Promise.all` and `Promise.race` to group promises together and wrap them in a single promise that returns all the results from all the promises or from the first one to complete.

### Introduction to RxJS
* We understood the meaning of a `Stream`
* We defined what an `Observer<T>` is and understood that it has 3 methods
    * `next(T)`
    * `complete()`
    * `error(err)`
* We understood that `Observable<T>` is an object that allows observers to subscribe
    * `subscribe(Observer<T>)`
* We saw how to define an observer explicitly by supplying the 3 methods and their implementation
* We saw how to create an observable using the `interval` operator
* We saw that 2 observers that subscribe on different times, get different sets of events that are not synchronized
* We understoof the difference between **cold** observables and **warm** observables
* We saw how to create a custom observable using the observable constructor
* We got familiar with the `Subject` object and understood that it is basically an event...
* We learned about `BehaviorSubject` and understood that it is just a subject that sends the latest event to a new observer on the moment of subscription
* We learned how to develop stateful services using `BehaviorSubject` and expose it as an observable using the `.asObservable()` method