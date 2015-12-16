### Without losing too much time into discussion, I summarise the findings for Node.js good practices and conventions for file structure


As per [here](http://stackoverflow.com/questions/18927298/node-js-project-naming-conventions-for-files-folders/20885809#20885809), there is **no standard**, thus I set our standard to be:

```
README, licences, and other files
package.json      <!-- handle our npm packages -->
log/
tests/            <!-- container of all test data -->
lib/              <!-- container of all application data -->
-- server.js         <!-- setup our application -->
-- core.js
-- app/         <!-- unused as of now -->
-- config/
------ logger.js  <!-- the logging configuration -->
------ config.json  <!-- some settings -->

```