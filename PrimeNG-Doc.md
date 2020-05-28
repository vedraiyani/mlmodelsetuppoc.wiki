## Introduction
Your perfect companion for Angular featuring elegant, high-performance, accessible and fully customizable UI Components.

PrimeNG is a collection of rich UI components for Angular. All widgets are open source and free to use under MIT License. PrimeNG is developed by PrimeTek Informatics, a vendor with years of expertise in developing open source UI solutions. For project news and updates, please follow us on twitter and visit our blog.

* 80+ Components: The most complete set of native widgets featuring 80+ easy to use components for all your UI requirements.
* Open Source: Hosted at GitHub, all widgets are open source and free to use under MIT license. Feel the power of open source.
* Productivity: Allocate your valuable time on business logic rather than dealing with the complex user interface requirements.
* Themes: Don't get tied up in just one look&feel. Choose from a variety of options including material and flat design.
* Templates: Professionally designed highly customizable native Angular CLI application templates to get started in no time.
* Mobile: Enhanced mobile user experience with touch optimized responsive design elements.

## Github/Demo link
### Tested Version : 9.0.6

https://github.com/vedraiyani/mlmodelsetuppoc/  
https://vedraiyani.github.io/mlmodelsetuppoc/

## Pros and Cons

### Pros:
I don’t want to sound too biased, so I want to start with mentioning some real advantages that this library has. First of all, it is well composed and pretty much understandable (though I’ll talk on some consistency issues later), it’s source code is clear and for the most part, well organized, and it can be used easily with Angular. It has been a real pleasure diving into it (I was very excited on commiting my first contribution), and it really boosts ones knowledge of how Angular components do really interact.

### Cons:
* Inconsistent API. The problem with PrimeNG here is that it consists of components, but fails to provide all (or at least basic) events to bind from your code to.Take, for example, the AutoComplete component. This particular issue is related to a previous version and is fixed by now, but there are lots of other similar missing API points. The ‘p-AutoComplete’ component provided an (onFocus) output, which emitted the (focus) event of the original input element inside that component, but it did not provide an (onBlur) output! The client needed to show an info label whenever user focuses on the autocomplete input, which was easily done with the (onFocus) output, and, logically, the message would have been removed as soon as the user navigated away from the input, which was, on the contrary, impossible, because there was no event to bind a method to.
* Not fully customizable. 
* Not fully template support
* Making things programmatically
* Better view assumption
* the documentation can be misguiding


## Accessibility
https://github.com/primefaces/primeng/wiki/Accessibility

RTL
RTL is enabled by adding "ui-rtl" style class along with dir="rtl" to an ancestor element of PrimeNG components.
https://primefaces.org/primeng/showcase/#/rtl

Responsive
.ui-fluid style class provides fluid width to components for efficient use of space in screen. This example demonstrates ui-fluid in combination with Grid CSS and the components having built-in responsive modes like Table. Note that Grid CSS is not mandatory, any grid system can be used with ui-fluid.
https://primefaces.org/primeng/showcase/#/responsive

## i18n support
https://angular.io/guide/i18n

## Performance
## Deploy to CF cloud using containers