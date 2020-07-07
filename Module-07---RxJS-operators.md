## Module 07 - RxJS Part 2 - Operators

### Projects:
|     |     |
| --- | --- |
| [fun-with-rxjs](https://github.com/kobi2294/Course-062020-Yael-Angular/tree/master/Module%2007/fun-with-rxjs) | Introduction to RxJS - Part 2|
| [reactive-colors](https://github.com/kobi2294/Course-062020-Yael-Angular/tree/master/Module%2007/reactive-colors) | Reactive operators |
| [fun-with-http](https://github.com/kobi2294/Course-062020-Yael-Angular/tree/master/Module%2007/fun-with-http) | Introduction to `HttpClient' Module |

### Pure Reactive Apps using `BehaviorSubjects` and `Async pipe`
* We created an editor component and used the service to increment and decrement the counter
* We created a presenter component to present the counter. 
    * We have subscribed to the observable and updates a local field
    * We usec simple binding to present the value
* We understood that using subscribe without unsubscribing creates memory leaks and performance hits, and saw how to unsubscribe from an observable
* We saw how to use `|async` in the html templates so we can bind directly to the `Observable` and avoid having to use `subscribe` and `unsubscribe`

### Introduction to `RxJS` operators
* We talked about the concept of operators in math, strings and arrays
* We understood that RxJS operators create observables. 
* We saw 3 documentation web sites that serve as reference guide for reactive operators
    * [ReactiveX docs](http://reactivex.io/)
    * [RxJS docs](https://rxjs-dev.firebaseapp.com/)
    * [Rx Marbles](https://rxmarbles.com/)
* We covered some simple operators
    * [map](https://rxjs-dev.firebaseapp.com/api/operators/map)
    * [interval](https://rxjs-dev.firebaseapp.com/api/index/function/interval)
    * [filter](https://rxjs-dev.firebaseapp.com/api/operators/filter)
    * [take](https://rxjs-dev.firebaseapp.com/api/operators/take)
    * [takeLast](https://rxjs-dev.firebaseapp.com/api/operators/takeLast)
    * [skip](https://rxjs-dev.firebaseapp.com/api/operators/skip)
    * [skipLast](https://rxjs-dev.firebaseapp.com/api/operators/skipLast)
    * [merge](https://rxjs-dev.firebaseapp.com/api/index/function/merge)
* We created an example that uses observable to convert user search keyword into a list of matching results (Colors)
* We Understood that the `map` operator cannot be used when we apply an asyncronous function on each event because it creates an Observable of Promises
* We saw how to use `flatMap` and `switchMap` as asynchronous alternative for map when using async projections
* We understood the difference between [mergeMap](https://rxjs-dev.firebaseapp.com/api/operators/mergeMap) and [switchMap](https://rxjs-dev.firebaseapp.com/api/operators/switchMap)

### Introduction to Http in Angular
* We discussed internet protocols: IP, TCP, UDP, HTTP, FTP
* We talked about the structure of Http Request - Verb, URL, Header, Body
* We talked about the various types of verbs: 
    * `GET` to query a single or a list of objects
    * `POST` to add a new object
    * `PUT` to update an entire existing object
    * `DELETE` to delete an existing object or list of objects
    * `PATCH` to modify a part of an existing object (several fields only)
* We used `HttpClientModule` to provide our services with the `HttpClient` service
* We used the `HttpClient` Service to create web requests to an online api called [TV Maze](https://www.tvmaze.com/api)
* We saw that the `HttpClient` methods all return Observables
    * Which means that no request happens until we subscribe
    * Which also means that if we subscribe 3 times, we run the request 3 times...
* We saw that it is preferable to use the `toPromise` operator, to convert the observable to promise.
* We saw how to use sites like [QuickType](https://app.quicktype.io/) to automatically generate model for json data
