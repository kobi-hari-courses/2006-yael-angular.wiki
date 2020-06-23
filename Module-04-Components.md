## Module 04 - Components 
### Projects:
|     |     |
| --- | --- |
| [ex1-pop-quiz](https://github.com/kobi2294/Course-062020-Yael-Angular/tree/master/Module%2004/ex1-pop-quiz) | The solution to the class exercise practicing components |
| [notepad](https://github.com/kobi2294/Course-062020-Yael-Angular/tree/master/Module%2004/notepad) | Componentization of the notepad app using Input and Output |
| [fun-with-content](https://github.com/kobi2294/Course-062020-Yael-Angular/tree/master/Module%2004/fun-with-content) | Using ng-content in components |

### Ex1 Solution
* We saw how to style a view with various visual states
* How to use `[class.X]` to mark different attributes of the state
* How to use CSS combinators to select elements in specific state to style them

### Componantization of the notepad component
* We agreed that writing full scale applications in one component is difficult to maintain, which is why angular was built to support multi-component applications
* We created a `title` component that presents a title
* We have used the `@Input` Decorator to add input properties that may be passed through the HTML
* We saw the difference between passing data using `[prop]="expression"` syntax and `prop="text"` syntax. Where the first is used to bind data from the view model, and the second is used to pass a hard coded string.
* We used the cli to auto-generate components using `ng g c components/component-name`. See more details [Here](https://angular.io/cli/generate#component)
* We used the `@Output` Directive and the `EventMitter<T>` class to create our own events and raise them in our components
* We used the `(event)="action()"` Syntax to respond to an event in the container component
* We used the `$event` keyword to access event data
* We learned about the lifecycle hooks and specifically saw how to use `OnInit` to validate inputs

### Using ng-content in our components
* We created the [Fun With Components](https://github.com/kobi2294/Mataf/tree/master/Day%2002/fun-with-components) project. 
* We have created an expander component that displays a header and a content, and allows to toggle the content visibility.
* We used `<ng-content>` to inject the content into the template
* We used `<ng-content select="selector">` syntax to inject specific parts of the content into our template
* We used the `<ng-content select="[attribute]">` syntax to select content parts by attribute

### Homework
* Attached is a presentation and a video that present an exercise and its solution
* [The presentation](https://www.dropbox.com/s/rkhx8ge3lj5um6t/Description.pptx?dl=0)
* [The Video](https://www.dropbox.com/s/8ybqibl7geul9bm/Solution.mp4?dl=0)


Good Luck :-)
