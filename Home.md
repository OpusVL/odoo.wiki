Welcome to the OpusVL/odoo wiki!

## Odoo 8.6

This is a fork, with our own patches, of Odoo's saas-6 branch.

### upstream Security Advisories July 2016

* 2016-07a-login-redirect - applied via pull from saas-6
* 2016-07b-ogone-eval - This advisory is for 9.0 branch, however I've set groups="base.group_system" in the equivalent field "s2s_cb_eval" anyway.  See commit 2d51ec9 .  Look here first for bugs around permissions!
* 2016-07c-unsafe-pickle - Advisory for 9.0, and there's no 'pos_cache' module in 8.6 so isn't affected
* 2016-07d-unsafe-eval - Advisory is for 9.0, and the files patched by the given patch don't exist in 8.6 branch.  I've looked for similarly named files in the same addons trees too.
* 2016-07e-portal-wizard - patch already applied (probably from last pull from saas-6 branch)

## Odoo Technical Guidelines

* [[Contributing]]
* [Translating](https://github.com/odoo/odoo/wiki/Translations)
* [Technical Documentation](https://www.odoo.com/documentation/8.0/)
* [[GitHub Transition]] summary page.

**Useful pull request filters**

- [Pull requests assigned to me](https://github.com/pulls/assigned)
- [External pull requests](https://github.com/odoo/odoo/pulls?q=is%3Apr+-label%3ARD+-label%3AOE+is%3Aopen+sort%3Aupdated-desc)
    - [to process](https://github.com/odoo/odoo/pulls?q=is%3Apr+no%3Alabel+is%3Aopen+sort%3Aupdated-desc+no%3Aassignee)
    - [blocked](https://github.com/odoo/odoo/pulls?q=is%3Apr+-label%3ARD+-label%3AOE+label%3Ablocked+is%3Aopen+sort%3Aupdated-desc)
- [Odoo Enterprise pull request](https://github.com/odoo/odoo/pulls?q=is%3Apr+label%3AOE+is%3Aopen+)
- [Odoo Internal RD pull requests](https://github.com/odoo/odoo/pulls?q=is%3Apr+label%3ARD+is%3Aopen+) 

**Useful issue filters**

- [Issues assigned to me](https://github.com/issues/assigned)
- [Unqualified bugs](https://github.com/odoo/odoo/issues?q=is%3Aopen+is%3Aissue+no%3Alabel+no%3Aassignee)
- [Qualified: confirmed](https://github.com/odoo/odoo/issues?q=is%3Aopen+is%3Aissue+label%3Aconfirmed)
- [Qualified: wishlist](https://github.com/odoo/odoo/issues?q=is%3Aopen+is%3Aissue+label%3Awishlist)
