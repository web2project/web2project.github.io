---
layout: module
title: Holiday Module

category: addon-module

module_name: Holiday
module_path: holiday
module_creator: Jacques Archimède (Eureka)
module_devs: Jacques Archimède (Eureka)<br />& D. Keith Casey, Jr (caseysoftware)
module_version: 1.1
module_source: https://github.com/web2project/modules-holiday
module_download: https://github.com/web2project/modules-holiday/archive/holiday-v1.1.zip
---

<div class="warning">
    <strong>Not for web2project 5.x.</strong> Holiday 1.1 is for web2project 4.x. Don't install it on 5.x: it doesn't load there, and while it is active, calendars, task saves and cost reports fail with a fatal error (<a href="https://github.com/web2project/modules-holiday/issues/2">modules-holiday#2</a>). Its features are being rebuilt in core as the working calendar: company holidays are planned for 5.3, public holidays for 5.3 or 5.4, and time away from people's calendars for 5.4. See <a href="https://github.com/orgs/web2project/discussions/646">Discussion #646</a>.
</div>

The rest of this page describes version 1.1 on web2project 4.x.

## Module Overview

This module allows you to set the working time of your company and your users based on standard calendar for your country and your region.

This module integrates the [PEAR Date_Holidays package library](http://pear.php.net/package/Date_Holidays/) for calculating public holidays.

## INSTALLATION (web2project 4.x only)

1. To install this module, please follow the standard module installation procedure. Download the latest version from the [modules-holiday repository](https://github.com/web2project/modules-holiday) and unzip this directory into your web2project/modules directory.
1. Select to System Admin -> View Modules and you should see "holiday" near the bottom of the list.
1. On the "Holiday" row, select "install". The screen should refresh. Now select "hidden" and then "disabled" to make it display in your module navigation.

## Usage

The module adds two tabs.

<a href="/assets/docs/holiday/company_working_time.jpg"><img src="/assets/docs/holiday/thumb-company_working_time.jpg" alt="Holiday: company working time" /></a>

**Company working time** sets the working calendar for everyone. Choose a **Standard calendar** (the public holidays of a country, with an optional **Standard calendar filter** for a region), tick the **Working days in the week**, set the **Working times**, and select "save". To mark individual days, drag the mouse pointer over them on the year calendar, Ctrl-click to add or remove single days, and choose "Add to public holidays" or "Add to working days". The key shows calendar and company workdays and holidays.

<a href="/assets/docs/holiday/user_holidays.jpg"><img src="/assets/docs/holiday/thumb-user_holidays.jpg" alt="Holiday: user holidays" /></a>

**User vacations/holidays** does the same for one person. Choose the user, or "[My vacations/holidays]", select the days and choose "Add to user holidays" or "Add to working days".

## Release Notes

### Updated in 1.1

* Removed numerous methods that are now implemented in core
* Minor improvements to layout and CSS

### Updated in 1.0

* Initial release for web2project

### Open Issues:

1. No known issues.

### Development Status

* v1.0 Conversion to web2project: May 2011
* <s>v0.2 Original Development for dotproject: December 2008</s>

## Additional Notes

The public holidays for a country is implemented as a "Driver". The following drivers are available:

* Australia (Sam Wilson <sam@archives.org.au>)
* Western Australia (Sam Wilson <sam@archives.org.au>)
* Austria (Klemens Ullmann <klemens@ull.at>)
* Brazil (Igor Feghali <ifeghali@php.net>)
* Croatia (Valentin Vidic <Valentin.Vidic@CARNet.hr>)
* Denmark (Henrik Hansen <hh@fsck.dk>)
* England Wales (Tim Dodge <timmy@invisibles.org>)
* France (Jacques Archimède <eureka@dbmail.com>)
* Germany (Carsten Lucke <luckec@tool-garage.de>)
* Iceland (Ken Guest <kguest@php.net>)
* Ireland (Ken Guest <kguest@php.net>)
* Italy (Valerio Pulese <valerio@dei.unipd.it>)
* Japan (Hideyuki Shimooka <shimooka@doyouphp.jp>)
* Netherlands (Jos van der Woude <jos@veerkade.com>)
* New Zealand (sasquatch58)
* Norway (Vegard Fiksdal <fiksdal@sensorlink.no>)
* Portugal (Klemens Ullmann <klemens@ull.at>)
* Romania (Ken Guest <kguest@php.net>)
* SanMarino (Andrea Venturi <a.venturi@gmail.com>)
* Slovenia (Jakob Munih <jakob.munih@obala.si>)
* Spain (Jesús Espino <jespinog@gmail.com>)
* Sweden (Anders Karlsson <anders.x.karlsson@tdcsong.se>)
* UNO (Carsten Lucke <luckec@tool-garage.de>)
* USA (Kevin English <kevin@x5dev.com>)
* Ukraine (Ken Guest <kguest@php.net>)
* Venezuela (Alan Mizrahi)

Some of these drivers are based on special drivers:

* Christian (Carsten Lucke <luckec@tool-garage.de>)
* Composite (Carsten Lucke <luckec@tool-garage.de>)
* Discordian (Stephan 'Da:Sourcerer' Hohmann <webmaster@dasourcerer.net>)
* Eastern Christian (Ken Guest <ken@linux.ie>)
* Islamic (Eureka <eureka@dbmail.com>)
* Jewish (Carsten Lucke <luckec@tool-garage.de>)