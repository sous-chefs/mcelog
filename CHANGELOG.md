# mcelog Cookbook CHANGELOG

This file is used to list changes made in each version of the mcelog cookbook.

## [3.0.1](https://github.com/sous-chefs/mcelog/compare/v3.0.0...v3.0.1) (2026-12-08)


### Bug Fixes

* **ci:** grant PR title validation access ([9f0fa06](https://github.com/sous-chefs/mcelog/commit/9f0fa069da2fa5ed49c6d8b0003f1fbbf482855a))

## [3.0.0](https://github.com/sous-chefs/mcelog/compare/v2.2.4...v3.0.0) (2026-04-29)


### ⚠ BREAKING CHANGES

* migrate mcelog to custom resources ([#46](https://github.com/sous-chefs/mcelog/issues/46))

### Features

* migrate mcelog to custom resources ([#46](https://github.com/sous-chefs/mcelog/issues/46)) ([055f4e7](https://github.com/sous-chefs/mcelog/commit/055f4e77d99e5b95581b7738fbeb51e8182bf878))


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#41](https://github.com/sous-chefs/mcelog/issues/41)) ([eccab3f](https://github.com/sous-chefs/mcelog/commit/eccab3fcbd0564ea5df438b276358ed3b758068e))

## [2.2.4](https://github.com/sous-chefs/mcelog/compare/2.2.3...v2.2.4) (2025-10-15)


### Bug Fixes

* **ci:** Update workflows to use release pipeline ([#41](https://github.com/sous-chefs/mcelog/issues/41)) ([eccab3f](https://github.com/sous-chefs/mcelog/commit/eccab3fcbd0564ea5df438b276358ed3b758068e))

## 2.2.0 - *2023-10-31*

* Fix markdown in contributing docs

## 2.1.6 - *2023-03-02*

* Standardise files with files in sous-chefs/repo-management

## 2.1.5 - *2023-03-02*

* Standardise files with files in sous-chefs/repo-management

## 2.1.4 - *2022-02-08*

* Remove delivery folder

## 2.1.3 - *2021-08-30*

* Standardise files with files in sous-chefs/repo-management

## 2.1.2 - *2021-06-01*

* Standardise files with files in sous-chefs/repo-management

## 2.1.1 - *2021-06-01*

* Standardise files with files in sous-chefs/repo-management

## 2.1.0 - *2021-03-22*

* Cookstyle fixes
* Sous Chefs Adoption

## 2.0.1 (2020-01-02)

* Correct path of mcelog.conf for rhel fedora - [@ashangit](https://github.com/ashangit)
* Update specs to 16.04 - [@tas50](https://github.com/tas50)
* Updates for cookstyle - [@tas50](https://github.com/tas50)

## 2.0.0 (2017-03-01)

* Use ChefDK for test deps and not the Gemfile
* Add Github issue and PR templates
* Test using Local Delivery and not Rake
* Move ownership over to Chef from tas50
* Require Chef 12.1+

## v1.0.0 (2016-01-31)

* Add integration testing with Test Kitchen and kitchen-docker in Travis CI
* Add support for RHEL 7
* Bump the minimum RHEL release to 6 as 5 was actually broken before
* Add inspec tests to ensure the service is started
* Remove the attributes for service name and config dir and instead use helper methods

## v0.2.0

* Use standard Chef .gitignore file
* Add travis.yml file for testing
* Remove use of hash rockets in the rubocop.yml file
* Add a Berksfile
* Add a Contributing doc
* Update and breakout deps in the Gemfile
* Add badges and requirements information to the readme
* Add chefignore to limit what files are uploaded to the server
* Add basic chefspec converge test
* Add source\_url and issues\_url to metadata.rb
* Add a changelog file
