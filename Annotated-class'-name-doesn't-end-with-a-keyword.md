Our test automation framework somehow needs to know about what kind of classes it can execute. For that purpose we can say that executable Feature classes are annotated with a custom `@Feature` annotation to be recognized by the framework,
besides having the *Feature postfix in class names as a naming convention.

That annotation may be placed in the `examples.gherkin.annotation` package.

To apply our inspection only to actual Feature classes, we will add another criteria to narrow down the classes examined.
We can leverage the existing templates, and use the one named *annotated classes*:
```java
@$Annotation$( )
class $Class$ {}
```

### Criteria for the annotation
In this template there is another variable, `$Annotation$`, for the class level annotation, which we will be able to configure in the *Edit Variables* dialog.

So to make sure that only actual executable Feature classes are inspected, we need to define the annotation. The trick here, compared to the class name variable, is that
this time you need to specify the reference of the annotation (`examples.gherkin.annotation.Feature`) and not just its name (Feature).

Thus, the **Text/regex** field will have this value:
```
examples\.gherkin\.annotation\.Feature
```

Notice the escaping of dots. Though packages in Java are always separated by dots, escaping them makes it a bit more fail-proof, not allowing values like `examples-gherkin:annotation=Feature`.

> TIP: if you are not sure whether your regex is correct, you can quickly check it via the light bulb icon appearing at the left hand side of the field.

### The class name criteria
Now that we are done with configuring the annotation, we can move on to the class name.

Since we still want to find class names that doesn't end with *Feature*, we can use the same regex as we used in the first example:
```
.*(?<!Feature)$
```

### Finalization
If you want to make sure that this template is only applied to classes, you need to manually insert the script from the first example: `!__context__.interface && !__context__.enum`, because the template used this time doesn't have it by default.

**Previous: [Class name doesn't end with a certain keyword](https://github.com/picimako/intellij-inspections/wiki/Class name doesn't end with a certain keyword)**
**Next: [Class, having name ending with Feature, is not annotated as Feature](https://github.com/picimako/intellij-inspections/wiki/Class,-having-name-ending-with-Feature,-is-not-annotated-as-Feature)**