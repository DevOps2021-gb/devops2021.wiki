## qulice (source code quality police) - Redacted
Combines a few (pre-configured) static analysis tools (checkstyle, PMD, Findbugs, ...).

[qulice documentation](https://www.qulice.com/)

Reasons we removed qulice
* Its claim that rules could be excluded was incorrect thus all the wrong, useless and unwanted rules had to be implemented, which would have made the coding style many times worse 


## PMD
todo

## forbidden-apis
Detects and forbids invocations of specific method/class/field (like reading from a text stream without a charset).

[forbidden-apis github](https://github.com/policeman-tools/forbidden-apis)