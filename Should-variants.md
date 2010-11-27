Below is a listing of all the variety of `should` assertions.

* [should](#should)
* [should-not](#should-not)
* [should=](#should=)
* [should-not=](#should-not=)
* [should-fail](#should-fail)
* [should-throw](#should-throw)
* [should-not-throw](#should-not-throw)

<a name="should"/>
## should
Asserts the truthy-ness of a form

     (should true) ; passes
     (should false) ; fails

<a name="should-not"/>
## should-not
Asserts the falsy-ness of a form

     (should true) ; fails
     (should false) ; passes

<a name="should="/>
## should=
Asserts that two forms evaluate to equal values, with the expexcted value as the first parameter.

     (should= 1 1) ; passes
     (should= 1 2) ; fails

<a name="should-not="/>
## should-not=
Asserts that two forms evaluate to equal values, with the expexcted value as the first parameter.

     (should-not= 1 1) ; fails
     (should-not= 1 2) ; passes
