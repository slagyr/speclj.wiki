Below is a listing of all the variety of `should` assertions.

* [should](#should)
* [should-not](#should-not)
* [should=](#should=)
* [should-not=](#should-not=)
* [should-contain](#should-contain)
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

     (should-not true) ; fails
     (should-not false) ; passes

<a name="should="/>
## should=
Asserts that two forms evaluate to equal values, with the expexcted value as the first parameter.

     (should= 1 1) ; passes
     (should= 1 2) ; fails

<a name="should-not="/>
## should-not=
Asserts that two forms evaluate to inequal values, with the unexpexcted value as the first parameter.

     (should-not= 1 1) ; fails
     (should-not= 1 2) ; passes

<a name="should-contain"/>
## should-contain
Asserts that a string is a substring of another.

     (should-contain "z" "foo") ; fails
     (should-contain "f" "foo") ; passes

<a name="should-fail"/>
## should-fail
Forces a failure. An optional message may be passed in.

     (should-fail) ; fails
     (should-fail "my message") ; fails and "my message" is used as failure message

<a name="should-throw"/>
## should-throw
  Asserts that a Throwable is throws by the evaluation of a form.

  When an class is passed, it assets that the thrown Exception is an instance of the class.

  When a string is also passed, it asserts that the message of the Exception is equal to the string.

    (should-throw (+ 1 1)) ; fails
    (should-throw (Exception.)) ; passes
    (should-throw NullPointerException (Exception.)) ; fails
    (should-throw Exception (NullPointerException.)) ; passes
    (should-throw Exception "Foo" (Exception. "Bar")) ; fails
    (should-throw Exception "Foo" (Exception. "Foo")) ; passes

<a name="should-not-throw"/>
## should-not-throw
 Asserts that nothing is thrown by the evaluation of a form.

    (should-not-throw (+ 1 1)) ; passes
    (should-not-throw (Exception.)) ; fails