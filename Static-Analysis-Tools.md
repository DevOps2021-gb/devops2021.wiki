## qulice (source code quality police) - Redacted
Combines a few (pre-configured) static analysis tools (checkstyle, PMD, Findbugs, ...).

[qulice documentation](https://www.qulice.com/)

Reasons we removed qulice
* qulice is an aggregate of Checkstyle and PMD, but configured in such a way that rules cannot be modified or excluded. Entire files or sections of code must be explicitly excluded from checks, rather than enabling us to exclude specific rules. We found this to be very impractical, as we disagreed with a fair bit of rules enforced by qulice.

## PMD
todo

## forbidden-apis
Detects and forbids invocations of specific method/class/field (like reading from a text stream without a charset).

[forbidden-apis github](https://github.com/policeman-tools/forbidden-apis)