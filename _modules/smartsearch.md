---
layout: module
title: SmartSearch Module

category: core-module

module_name: Smartsearch
module_path: smartsearch
module_creator: dotProject
module_devs: web2project
module_version: 5.0
module_source: https://github.com/web2project/web2project
module_download: https://github.com/web2project/web2project/releases
---

## Module Overview

The SmartSearch Module in web2project allows you to perform global searches for data throughout the system. You reach it through the Global Search box in the bar at the top of every page; on a phone-sized screen the box is at the top of the sidebar (v5.1). Since v5.0 SmartSearch itself is hidden from the sidebar.

### To View The SmartSearch Module

At the top of every page in web2project you’ll notice a text box called “Global Search”. When you type data into this text box and hit enter or return the SmartSearch begins to function and will display your results within the module itself.

To list SmartSearch in the sidebar as well, under *Tools*, set it to “visible” under System Admin → View Modules.

SmartSearch, and the search boxes on the Companies, Contacts, Departments, Links, Tasks and User Admin lists, look for exactly what you type. The characters `%` and `_` match themselves; they aren't wildcards.

### Understanding the Interface

<a href="/assets/docs/smartsearch/index.png"><img src="/assets/docs/smartsearch/thumb-index.png" alt="SmartSearch: list view" /></a>

After you perform your initial search the SmartSearch Module will display the results for each module that has data related to your criteria.

For example, if you performed a search for the word “Training” lets assume that you have a project containing the word “Training” as well as Task or Logs. The module will display the results for each module it found containing the word Training on separate rows in the results page.

What happens if the module displays too many results? The SmartSearch Module allows you to narrow down your search criteria. On the results page you will notice three checkboxes followed after the search box.

* All words
* Modules selection
* Advanced search

You can specify words and even choose to only search specific modules; in addition you can perform an advanced search to narrow down your results even more.

<a href="/assets/docs/smartsearch/options.png"><img src="/assets/docs/smartsearch/thumb-options.png" alt="SmartSearch: search options" /></a>

When you click in the Modules selection checkbox an array of checkboxes will appear, with “Select all” and “Deselect all” buttons. Click on the modules you wish to narrow your search to.

When you click on the Advanced Search three more text boxes appear in addition to more options that include:

* Ignore special chars
* Ignore case
* Display all fields
* Show empty

Simply choose your options and press the search button to perform your search.
