# StoreCore Roadmap

## Upcoming Release: Milestone StoreCore 0.1 Alpha 1 (0.1.0-alpha.1)

##### @package StoreCore\Core

- [x] MVC (model-view controller) PHP framework
- [x] [PSR-4 Autoloader](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-4-autoloader.md) compliant autoloader
- [ ] Full relational data model
- [x] Database backup and restore
- [x] Language support for English and Dutch
- [ ] Establish modules interoperability framework
- [x] [Observer design pattern](https://en.wikipedia.org/wiki/Observer_pattern)
- [ ] [PSR-6 Cache](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-6-cache.md) compliant full-page cache
- [ ] [PSR-6 Cache](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-6-cache.md) compliant assets cache
- [x] Automatic installation
- [ ] Automatic updates

##### @package StoreCore\Security

- [x] [PSR-3 Logger Interface](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-3-logger-interface.md) compliant logger
- [ ] [PCI DSS](https://www.pcisecuritystandards.org/pci_security/) compliant administration
- [ ] Cross-Origin Resource Sharing (CORS)
- [x] Blowfish and SHA-512 password encryption
- [x] IP blacklist
- [ ] IP whitelist for administrators
- [ ] Configurable `/admin/` HTTP directory

##### @package StoreCore\Marketing

- [x] HTTP content negotiation for languages
- [ ] Default storefront theme
- [ ] CSS editor for fonts, colours, and images
- [ ] HTML editor for product texts and info pages
- [ ] Google Analytics tracking support
- [ ] [Rich snippets for products](https://developers.google.com/structured-data/rich-snippets/products)

## Milestone StoreCore 0.2 Beta 1 (0.2.0-beta.1)

##### @package StoreCore\Core

- [ ] Fix all reported bugs and known issues
- [ ] Establish roadmap for feature request
- [ ] Language support for German and French
- [ ] Cyrillic script for Russian, Bulgarian, etc.

##### @package StoreCore\Marketing

- [ ] ReST API for product data
- [ ] Clicky tracking support

## Milestone StoreCore 1.0 Release Candidate 1 (1.0.0-rc.1)

Depending on the number of reported bugs, known issues, and feature requests, 
several beta versions might be needed before the first Release Candidate (RC1)
can be released.  Changes to RC1 should preferably be limited to minor details
and not fix any bugs nor refactor any interface.  In order to establish a truly
stable code base, new features will be added only in later minor updates
(version 1.1, version 1.2, et cetera).

- [ ] Complete all [PHPUnit](https://phpunit.de/) unit tests
- [ ] Software performance testing

## Future Releases: Milestones Not Yet Set

##### @package StoreCore\Core

- [ ] Language support for Spanish
- [ ] Language support for Russian
- [ ] Language support for Italian
