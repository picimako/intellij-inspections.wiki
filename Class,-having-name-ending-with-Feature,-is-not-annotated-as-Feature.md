You might also want to check for the opposite that we did in the last section.
It may not be enough to check whether a class having an annotation applied doesn't have a certain name, but also that a class with a certain name doesn't have a necessary annotation applied.

For this example we are again using the *annotated classes* predefined template:
```java
@$Annotation$( )
class $Class$ {}
```

We keep the Feature annotation pattern from the previous example, and still use
```
examples\.gherkin\.annotation\.Feature
```
However there are two differences this time. First, let's see the one that may be easier.

### Class name pattern
Since we only want to signal that a required annotation is missing, when the class name ends with Feature, we need to construct that pattern accordingly. A viable solution is:
```
.*Feature$
```

This regex pattern might be optimized, but for now this seems to be one of, if not the, simplest one.

### Minimum/maximum variable counts
The second difference is that we need to validate that the annotation is missing. For that we can use the **Minimum count** and **Maximum count** fields in the *Edit Variables* dialog, for the *Annotation* variable.

In the last example we left it at 1 and 1 by default, meaning that it can be present only once on the class. However, this time we need to change both of them to 0, meaning that it is not applied on the class.

TODO
```xml
<searchConfiguration name="Class, havig name ending with Feature, is not annotated as Feature." text="@$Annotation$( )&#10;class $Class$ {}" recursive="false" caseInsensitive="true" type="JAVA">
    <constraint name="Annotation" regexp="examples\.gherkin\.annotation\.Feature" minCount="0" maxCount="0" within="" contains="" />
    <constraint name="Class" regexp=".*Feature$" target="true" within="" contains="" />
</searchConfiguration>
```

**Previous: [Annotated class' name doesn't end with a keyword](https://github.com/picimako/intellij-inspections/wiki/Annotated-class'-name-doesn't-end-with-a-keyword)**
**Next: Coming soon...**