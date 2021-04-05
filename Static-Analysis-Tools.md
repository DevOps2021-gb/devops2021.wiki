## qulice (source code quality police) - Redacted
Combines a few (pre-configured) static analysis tools (checkstyle, PMD, Findbugs, ...).

[qulice documentation](https://www.qulice.com/)

Reasons we removed qulice
* qulice is an aggregate of Checkstyle and PMD, but configured in such a way that rules cannot be modified or excluded. Entire files or sections of code must be explicitly excluded from checks, rather than enabling us to exclude specific rules. We found this to be very impractical, as we disagreed with a fair bit of rules enforced by qulice.

## SonarCloud
Finds problems in code regarding bugs, security and "code smells" that increase code debt.

[Documentation for SonarCloud.](https://sonarcloud.io/documentation)

Reasons we integrated this tool:
* Has support for java
* Easy to integrate with github actions
* Easy to locate the problem in the source code, making it easy to find and fix it
* Provides reasons for why something is a problem and have suggestions for good ways of fixing it, meaning that we do not just fix something because it tells us to but also because we can see why it should be fixed.

## PMD
Analysis source code for flaws such as empty catch blocks, unused variables, unnecessary object creation, excessive use of newlines etc. It is possible to opt into more rulesets - and opt out of rules - but we are using the core java ruleset with no rules ignored and no additional packages opted into.

## forbidden-apis
Detects and forbids invocations of specific method/class/field (like reading from a text stream without a charset). Mostly checks for deprecated or unsafe methods, but also methods that have optional parameters that can influence the result if the default is used on different machine. In our case, we needed to specify locale on some string methods to ensure consistency.

[forbidden-apis github](https://github.com/policeman-tools/forbidden-apis)