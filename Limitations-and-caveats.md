There are a few limitations of the built-in template wizard:
- There are no separate error levels for each template. See [IDEA-178575](https://youtrack.jetbrains.com/issue/IDEA-178575).
- There is no support for Java import statements yet, so for example import order cannot be verified (to my best knowledge)
- More complex validations may be achievable using the wizard (maybe using Groovy scripts) but one might want to do some extra coding to be able to create them via creating an IntelliJ plugin with custom inspections.

**Previous:** [Introduction](/picimako/intellij-inspections/wiki/introduction)
**Next:** [Enable custom templates](/picimako/intellij-inspections/wiki/Enable-custom-templates)