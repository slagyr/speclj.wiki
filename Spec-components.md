Below is a listing of all the "spec components" allowed in a `describe`.  But first let's define `describe`.

## describe
Declares a new spec.  The body can contain any forms that evaluate to spec compoenents (it, before, after, with ...).

     (describe "Calculator"
       ... ; spec components
       )

# Spec Components

* [it](#it)
* [before](#before)
* [after](#after)
* [before-all](#before-all)
* [after-all](#after-all)
* [with](#with)
* [around](#around)

## it
<a name="it"/>
Declares a new characteristic (example in rspec).  The first parameter `name` should be a string the describes the characteristic.  The second parameter `body` may be any forms but aught to have at least one `should` assertion.

     (it "adds numbers"
       (should= 2 (+ 1 1)))

## before
<a name="before"/>
Declares a function that is invoked before each characteristic in the containing describe scope is evaluated. The body
 may consist of any forms, presumably ones that perform side effects.

     (before (println "A spec is about to be evaluated"))

## after
<a name="after"/>
Declares a function that is invoked after each characteristic in the containing describe scope is evaluated. The body
 may consist of any forms, presumably ones that perform side effects.

     (after (println "A spec has just been evaluated"))


