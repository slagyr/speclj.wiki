Below is a listing of all the "spec components" allowed in a `describe`.  But first let's define `describe`.

## describe
Declares a new spec.  The body can contain any forms that evaluate to spec compoenents (it, before, after, with ...).

     (describe "Calculator"
       ... ; spec components
       )

# Spec Components

* [it](#it)

<a name="it"/>
## it
Declares a new characteristic (example in rspec).  The first parameter `name` should be a string the describes the characteristic.  The second parameter `body` may be any forms but aught to have at least one `should` assertion.

     (it "adds numbers"
       (should= 2 (+ 1 1)))
