
**Remember to check the date this page was last updated and submit updates as you find them!**

**This only applies to the 9.x-4.x Branch (our main, working code in Tripal 4). Feel free to include branch-specific changes at the bottom under "Branch-Specific Changes" with the branch specified.**

## Highest Level Overview:

* `tripal`: contains all generic Tripal functionality with a focus on APIs + Vocabularies, and Entities.
* `tripal_chado`: implements APIs in the `tripal` folder with specifics for supporting Chado. Additionally, this includes many data importers and eventually fields, as well as, Chado-specific APIs.
* `tripal_console`: Tripal implementations of [Drupal Console commands](https://drupalconsole.com/docs/ro/commands/). This is focused on making the development of Tripal easier and is meant to include commands for generating Tripal/Chado plugin files and re-writing Tripal 3 field classes in the new Tripal 4 way. Note: [Drush commands](https://www.drush.org/latest/) are still used for the administration of Tripal and should go in the appropriate submodule.
* `tripaldocker`: Provides a [Docker](https://www.docker.com/) image currently focused on Tripal development. There is a plan to make this a production-ready Docker image in the future.
* `docs`: contains our [official Tripal 4 ReadtheDocs documentation](https://tripal4.readthedocs.io/en/latest/). Note: This wiki is a staging ground for these docs.
* `.github`: contains GitHub-specific files such as our [testing workflow/actions](https://github.com/tripal/t4d8/actions).
* `.gitignore`: includes patterns for files that should not be committed to our repository using git.
* `composer.json`: described our PHP package to [Packagist](https://packagist.org/packages/tripal/tripal) using [Composer](https://getcomposer.org/).
* `composer.lock`: formed when you install Tripal using composer and keeps track of any dependencies. We commit it so you can see versions of dependencies tests were last run using.
* `phpunit.xml`: our [PHPUnit](https://phpunit.readthedocs.io) test configuration.
* `README.md`: our face to the developer community and the best place to start.

