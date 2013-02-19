## Latest Release: Version: v3.8.0
**Date: 02/07/2013**

#### New Features
* Add the ability to write the word coordinates separately from the rest of the batch loading process.
* Minor updates to logging in title loader & holding loader

#### Bugs Fixes 
* Holding loader bug on material type fixed.

#### Deployment Notes
* No changes


## In Development: Version: v3.8.1 <a id="in-development"></a>
**Date: ???**

#### New Features
* Add additional material formats to parse and index during holding load process.
 * Microfilm Print Master
 * Microfilm Service Copy
 * Microform

#### Bugs Fixes 
* Fixes - error displaying in holdings data that has been updated in the 21st century
* Fixes - holdings display error from 866 so that preceding letter and '=' are not striped off in loading process. 
 * Example
  * Error: `<1867:3:25-6:17>`
  * Corrected: `s=<1867:3:25-6:17>`
* Updated solr doc to index display_title, which adds 245 $h to the display of the title in search results
* Fixed directory drop down to only put Puerto Rico in as a territory, not a state.

#### Deployment Notes
* Rerun holding loader: `django-admin.py load_holdings`
 * Changes to holding loader will reflect in data.
 * Material type updates will be loaded
* Reindex titles: `django-admin.py index_titles`
 * Updates solr doc to reflect changes