## First choice - redacted
We have chosen to use Travis as this is the only system we already know and have some experience with. Furthermore, all members of the group already has it installed.
We abandoned using Travis after a seemingly unending amount of errors related to files and folders not being added. This coupled with an ever closer deadline, the inability to proper share secrets and the unintuitive writing choices related to using Travis lead to its abandonment.

## Second choice
GitHub actions was originally abandoned as it was presented as a single point of failure. However, after realizing its use docker hub and digital ocean this became less of a concern. GitHub actions also had all the features needed, like triggers, stages, inclusions of premade and customizable images and support for secret not needing to be stored locally.