---
layout: default
title: What's New in this Release
nav_order: 2
parent: Home
---

# Version 1.5

* Horizon Reports uses a new bundler for creating client side browser packages. This should result in fewer files needing to be deployed to the web application folder. 

* There's a new Test button for [email settings]({% link _docs/studio/configuration/configuration-settings.md %}) that allows you to validate the settings directly from Studio.

* The email password in email settings is now masked. 

* Changing the default email settings for a project now no longer requires you to reload the application to use the new settings. 

* In a project with tenant support turned on, any users that are not a member of a tenant are now forced to use the default/Studio database connection if there's no Default connection string defined. 

* When choosing fields for a [join]({% link _docs/studio/datadictionary/creating-a-relation.md %}), the list is now sorted and displays both name and caption. 

## Bug Fixes

* Fixed an issue with the clearauth setting not always doing what it is supposed to do.

* Fixed a bug that caused the max login attempts setting to be set to 0. 

* Fixed an issue with ODBC connections using named parameters instead of converting to placeholder parameters. 

* Fixed some issues with tag syntax in the client UI. 

* Fixed a bug where the main bootstrap theme in the UI was not being loaded properly. 

* Fixed an issue where roles belonging to a tenant did not get imported properly when converting an old project. 

* Improved the quality of error messages returned from some API endpoints so that the user should see a more informative message.

* Updated various third party libraries to address security issues. 

* Fixed an issue with some schedule based events not getting logged. 

* Fixed missing margins in some places in the UI.

* Fixed a bug with join settings not refreshing after editing a join.