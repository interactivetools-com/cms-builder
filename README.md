# CMS Builder

PHP/MySQL content management system by [interactivetools.com](https://www.interactivetools.com/).

CMS Builder's source is not published here yet. This repo holds the release
files developers reference most:

- [CHANGELOG.md](CHANGELOG.md) - release history, requirements, and what changed per version
- [UPGRADING.md](UPGRADING.md) - what to check when upgrading: requirements, behavior changes, and custom-code notes

## Related Libraries

CMS Builder is built on our open-source libraries:

- **[ZenDB](https://github.com/interactivetools-com/ZenDB)** - injection-proof PHP/MySQL database layer with automatic XSS-safe output
- **[SmartArray](https://github.com/interactivetools-com/SmartArray)** - database rows as chainable collections, with fields that HTML-encode themselves on output
- **[SmartString](https://github.com/interactivetools-com/SmartString)** - XSS-safe strings for PHP templates: values HTML-encode themselves on echo, interpolation, and concatenation

## Questions?

Docs: https://www.interactivetools.com/docs/cmsbuilder/

Post questions and comments on our forum at https://www.interactivetools.com/forum/
