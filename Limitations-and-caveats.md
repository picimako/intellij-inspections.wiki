There are a few limitations of the built-in template wizard:
- There are no separate error levels for each template. See [IDEA-178575](https://youtrack.jetbrains.com/issue/IDEA-178575), [IDEA-52338](https://youtrack.jetbrains.com/issue/IDEA-52338).
- Structural search and replace doesn't correctly substitute annotation parameters. See [IDEA-65982](https://youtrack.jetbrains.com/issue/IDEA-65982)
- There is no support for Java import statements yet, so for example import order cannot be verified (to my best knowledge)
- More complex validations may be achievable using the wizard (maybe using Groovy scripts) but one might want to do some extra coding to be able to create them via creating an IntelliJ plugin with custom inspections.

There are a few limitations of the author (me) as well:
- I came up with the examples through trial and error, and with the help of a few articles on Stackoverflow and similar places, so they may not at all be perfect and optimal (considering e.g. performance).
- I am not an expert at regular expressions, so the regexes may be optimized as well.

**Previous:** [Introduction](/picimako/intellij-inspections/wiki/introduction)
**Next:** [Enable custom templates](/picimako/intellij-inspections/wiki/Enable-custom-templates)