## Installation

The extension should be installed with the TYPO3 extension
manager or with composer. During the installation some database tables will be created
and the list view plugin should appear in the plugin list afterwards.

To actually insert or edit a publication reference it is recommended
to use the frontend editor of the list view plugin.

**A note for admins:**

Pdf text searching has additional software requirements which are described in the **Administration** section.

## The list view plugin

[[/images/manual_html_af63579.png|The list view plugin]]

The frontend list view plugin shows a list of publication references
and optionally offers an editor for adding new and editing existing
publication references.

Before inserting the plugin into a page the default configuration and
the default style should be loaded into the page template. To do so
open the TypoScript template of the base page and go to the field
**Include static (from extensions)** . Here the following two items
should be listed.

* Publication list defaults (bib)
* Publication list CSS (bib)

Select both to get the default style.

[[/images/manual_html_m39d8805d.png|Select both to get the default style]]

Now go the page where the list should appear and insert the
**Publication list** frontend plugin. The most important thing to
configure afterwards is the storage folder for publication references.
Simply chose a storage folder in the  **Startingpoint** field of the
plugin. You can also select multiple storage folders or use recursive
folder lookup (enable secondary options). If no folder is selected the
current page will be used.

[[/images/manual_html_2a4722df.png]]

### The "General" configuration sheet

[[/images/manual_html_720906e7.png|General configuration]]

The general arrangement of the references in the list is defined by
the  **List type** .

**TypoScript (default)**

The list type is read from the
variable `plugin.tx_bib_pi1.display_mode`

**Simple**

A simple top down list.

**Year split**

A simple top down list with year separators that show the year of the
following references respectively.

**Year navigation**

This shows only publications of a selected year and a navigation bar
where the year can be chosen.

The  **Enumeration style** defines the symbol or number that will show
up in front of each references.

**TypoScript (default)**

The enumeration style is determined from the
variable `plugin.tx_bib_pi1.enum_style`

**Count (page)**

The running number of all references on the current page. In the
simple mode this means all references that pass the filter whereas in
the Year navigation mode this means all publications in the selected
year.

**Count (all)**

In the simple mode this equivalent to  **Count (page)** whereas in the
**Year navigation** mode this is the running number of all
publications in  *all* years.

**Bullet**

This shows a single bullet.

**None**

This shows no symbol at all.

**File Icon**

This a file icon which is a link when `file_url` is set

**Show search** enables the search bar.

**Show author browser** enables the author browser bar.

**Show preferences bar** enables the preferences bar which e. g.
allows to select the number of displayed references per page.

By default the references are sorted with respect to the following
database fields.

1.  year
2. bibtype
3. month
4. day
   If  **Split up bibliography types** is selected the sorting is
   performed in th following order
5. bibtype
6. year
7. month
8. day

and a bibliography type separator is inserted for each bibliography
type. The  **Date sorting** determines if the sorting by the date
fields is performed ascending or descending. **TypoScript (default)**

The date sorting order is read from the
variable `plugin.tx_bib_pi1.date_sorting`

**Descending**

Descending sorting (newest on top)

**Ascending**

Ascending sorting (oldest on top)

Only if  **Show abstracts** is selected abstracts of references will
be displayed.

**Nr. of references per page** can be set to a value greater than zero
to not show all references at once but to show them page wise. The
value determines the number of references on each page. A value of
zero means to show all references and if the value is -1 then the
number will be read from the TS variable
`plugin.tx_bib_pi1.items_per_page`.

Some publications have a long authors list which can be stripped down
to only the first nauthors by  **Nr. of authors to display** . In case
a publication has more authors than that the exceeding authors will be
abbreviated with  *et al.* . A value of zero means to show all authors
and if the value is -1 then the number will be read from the TS
variable `plugin.tx_bib_pi1.max_authors`.

Some statisticscan be displayed at the bottom of the publication list.
The  **Statistic mode** determines what should be displayed.

**TypoScript (default)**

The statistic mode is read from the
variable `plugin.tx_bib_pi1.stat_mode`

**None**

No statistics

**Total**

Show the total number of publications

**Year / Total**

Show number of publications in this year and the total number of
publications. This mode only works in the **Year Navigation** list
type. It falls back to **Total** in all other list types.

The  **Enable export links** switch enables the export links at the
bottom of a publication list.


### The "Filter" configuration sheet

[[/images/manual_html_19f4e193.png|Filter configuration]]

In the  **Filter** sheet several filters can be applied to the
publication list to e. g. select only publications of a certain author
in a certain year range. Thereby each filter has to be enabled with a
check button and configured by one or more rule fields. Most of the
filter rule fields are quite self explaining.

**Year(s)**

Years and year ranges must be comma separated. A year is simly a year
e. g. 2008but a year range can have one of three different
appearances.

* 2001-2012: All references from inclusive 2001 to inclusive 2012.
* -2002: All references up to inclusive 2002.
* 2004-: All references from inclusive 2004 on.

Year matches are interpreted as "The publication was in one of the
given years". A year filter rule could look like this

2003, -2002, 2004, 2005-2006

which is an inefficient version of

-2006

**Author(s)**

Author names must be separated by a new line.

- If no comma is present in a line then the string is interpreted as the
  surname.

- If a comma is present then the string before the comma is interpreted
  as the surnameand the string behind the comma is interpreted as the
  forenameor given name.

If the  **Author filter rule** is  **OR** a publication must have at
least one of the authors to be displayed. If it is  **AND** then the
publication list must include all of the authors to be displayed.

The selected authors can be highlighted if  **Highlight selected
authors** is activated. This even works when the author filter is not
enabled.


### The "FE editor" configuration sheet

[[/images/manual_html_2c0a2bec.png|FE Editor configuration]]

This sheets configures the frontend editor which is described in more
detail later.

## The frontend editor

The frontend editor can be either used by logged in backend users or
by frontend users that belong to a certain group which must be
configured in the TypoScript template. In either case

* the editor must be enabled in the list view plugin configuration
  sheet.


### Activation and configuration in the backend FlexForm

Once the list view plugin is inserted into a page open the plugin
configuration and select the sheet  **FE Editor** . Activate the check
button named  **Enable editor?** to enable the editor on this page.

The cite id generation options in the  **Fe editor** sheet control
whether the citeid of a publication should be generated automatically
on demand by a button press or not at all. This can be configured for
new and existing entries separately.

It is always a good idea to clear the page cache of the current page
after editing or inserting a reference. Only then it will show up for
all viewers of the web page immediately. To let the editor clear the
page cache of the current page automatically activate the check button
named  **Clear page cache after editing?** .

### Getting to the editor as a backend user

Simply logs in into the backend and then opens a second window or tab
for the frontend list view where the edit icons should turn up.
Sometimes a forced reload of the frontend page is required to make the
edit icons appear (caching). To do so hold down the  **Shift** key and
click the  **Reload** button of your browser.

Some notes for the administrator.

The user group must have modification rights for the bib tables.
This must be enabled in the TYPO3 group administration.

Generally the listing of bib tables should be disabled since
this would encourage users to use the backend to edit Publications.
Because of the partially normalized database layout this could mess up
the bib database.

### Getting to the editor as a frontend user

As a frontend user simply log in and go to the page where the list
view plugin is installed. The edit icons should now appear beneath the
publication reference entries. Sometimes a forced reload of the
frontend page is required to make the edit icons turn up (caching). To
do so hold down the  **Shift** key and click the  **Reload** button of
your browser.

Some notes for the administrator.

The frontend user groups that should be allowed to use the editor must
be configured in the TypoScript template by setting the variable `plugin.tx_bib_pi1.FE_edit_groups` to a comma separated list of frontend user group ids or to 'all'.

Here is an example that allows users in the group 34, 76 and 145 to
use the editor.

```
plugin.tx_bib_pi1 {
  FE_edit_groups = 34,76,145
}
```

### Using the editor

Once you're logged in into the backend reload the publication page in
a second window and some edit icons should turn up.

**Creating a new reference**

In the right top of the publication page (plugin) there should turn up
a plus icon. Click it to add a new publication reference.

**Edit/Hide a reference**

Beneath each reference there should be two buttons. One is for
*hiding* the reference the other one is for  *editing* the reference.

**Deleting a references**

Only the frontend reference editor holds a button which will delete a
reference.

Both saving and deletion of a publication reference must be confirmed
in the editor.

The reference editor itself should be quite self explaining.

### Custom citeid generators

There is one default citeid generator provided with this plugin but
you can create your own as well. To do so create a copy of the example
citeid creator file
`EXT:bib/res/class.tx_bib_citeid_generator_ext.php` and
adjust it to your needs. Don't edit the name of the generator class
since this is the class name bib will look for. Then tell
bib with the TypoScript variable `plugin.tx_bib_pi1.editor.citeid_generator_file` where your generator is stored. Here is a TypoScript example.

```
plugin {
  tx_bib_pi1 {
    editor {
      citeid_generator_file = /fileadmin/my_citeid_generator.php
    }
  }
}
```

## Single view

The single view must be enabled with TypoScript. The Reference Section
has an example how to do this.