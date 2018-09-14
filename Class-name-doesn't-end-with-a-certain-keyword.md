## The context
As a base context for this tutorial, let's say you have a custom test automation framework that supports writing BDD style acceptance tests. It has custom annotations, naming conventions, structure, etc.

Running BDD style tests, one needs a Gherkin file (with *.feature* extension), a test class that is associated with the execution of the Gherkin file's contents, also one or more step definition classes for providing
step definition methods for the feature file.

I may switch context and topic to something else for certain example to better suit the need of those, but it will be stated explicitly.

## Your first template
If you have automation in place and there are a bunch of test classes, there is at least some form of naming convention put in place on the project. One might be that test classes need to have *Feature* postfix,
e.g. `SearchResultsFeature.java`, since we are talking about BDD features.

Some developers always forget about this rule, and you want to prevent committing incorrectly named files to pull requests, and save time reminding them.

First, let's just create a simple signal for classes being named incorrectly, then later we can also provide an option to fix them.

For that, at the right side of the aforementioned pane, click the green + icon, and *Add Search Template...*.

You can find details about the functionality of each fields at https://www.jetbrains.com/help/idea/structural-search-and-replace-dialogs.html.

I encourage you to use the *Existing Templates...*, it can save you time and energy not needing to think about how the hell a certain thing needs to be implemented.

In this first example, since we want to validate the names of classes, choose the **classes** template. It should look like this:
```java
class $Class$ {}
```

Variables in these templates can be defined with any names enclosed by two **$** signs. The built in ones are lowercase with uppercase first letter. I usually define them as all uppercase, so that they are more distinguishable.
Each variable automatically appears in the **Edit Variables...** dialog.

In this template, the `$Class$` variable is already defined, which represents the name of the class. The empty class body doesn't mean an actual body, but instead that it doesn't matter what is in the class. It can be empty, or a thousand lines long.

So to validate the names of the classes, a pattern needs to be defined for the `$Class$` variable, for which you need to free your inner regex expert self.

Signaling of a code issue happens when all the criteria set in the template are met. Considering this, the class name's criteria needs to be that it doesn't end with *Feature*. Here is a possible regex to match against that:
```
.*(?<!Feature)$
```
meaning anything, not followed by *Feature* at the end of the class name.

You can simply paste this value to the **Text/Regex** field under the **Text constraints** section.

> The expression `(?<!a)b` is called Negative Lookbehind. You can find some details about it [here](https://www.regular-expressions.info/lookaround.html).

There are a few other settings as well in this dialog. Just to give you a short explanation about them (since I will give you specific examples working with them too):
- Having both **Minimum count** and **Maximum count** at 1 means that there is only one ... (TODO)
- The script `!__context__.interface && !__context__.enum` validates that the inspected class is not an interface and not an enum
- *This variable is target of the search* being ticked means that IntelliJ will highlight that part of the template in case of a match

Now you just need to save your template, give it a meaningful description, and you are good to go. Make sure to test that it indeed signals class names that don't end with the word *Feature*.

At this point you might be asking *"But the project shouldn't only consist of classes with Feature postfixed names."*, and that is right. This example was just to give you a glimpse of what can be achieved. We will improve this template further along the way.

One final note for this section: you want to make sure you give your template a descriptive name, since when an issue is found and something is highlighted, hovering the mouse over that highlight displays the description given
for that template.

**Previous:** [Enable custom templates](/picimako/intellij-inspections/wiki/Enable-custom-templates)
**Next:** [Class, having name ending with Feature, is not annotated as Feature](https://github.com/picimako/intellij-inspections/wiki/Class,-having-name-ending-with-Feature,-is-not-annotated-as-Feature)