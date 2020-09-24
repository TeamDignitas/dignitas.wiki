This guide aims to document maintenance actions that require sysadmin skills. Please refer to [[Moderator guide]] for maintenance that can be performed by moderators from the web interface.

### Exporting sample data

If you export a sample dataset, then your developers can import it and quickly start hacking away. Otherwise, they start with an empty database and need to do a lot of bootstrapping work.

Choose two publicly accesible URLs for the database schema and for the JSON data, for example on the shared drive. Export the database schema and data with

```bash
mysqldump --no-data dignitas > /path/to/database-schema.sql
php /path/to/scripts/exportSampleData.php > /path/to/sample-data.json
```

Currently you don't have too much control over what is being exported. The system selects five statements with their answers, comments, entities, relations, tags and so forth.

To import the sample data, your developers will have to edit `Config.php` and point `DATABASE_SCHEMA_URL` and `SAMPLE_DATA_URL` to the above URLs. Then they can run

```bash
tail -f /var/log/dignitas.log &   # to see what the script does
sudo php /path/to/scripts/importSampleData.php
```

This will wipe any locally saved data. The script is fairly informative about what it does and about its command-line options.

### Choosing your collation

Your site might use a language with a collation different from English. For example, in Romanian _a < ă < â_, so _xyzam_ should come before _xyzăl_ in search results. `utf8mb4_romanian_ci` accomplishes this, while `utf8mb4_general_ci` does not.

To specify your collation, please run `scripts/changeCollation.php <your_collation>`. You may need to rerun this as we add more fields that rely on alphabetical sorting. Just run it whenever you notice unordered results due to a bad collation.

### Scripts to run periodically

Here are brief description of scripts under the `scripts/` directory that should be run periodically (nightly is probably fine). Each script contains further comments.

* `checkLinksDomains.php`: Connects or disconnects links like `https://en.wikipedia.org/wiki/H%C3%B4tel_de_Ville,_Paris` from human-readable domain names like *Wikipedia*.
* `checkPossessive.php`: Checks that possessive forms are defined for authors who need them. For example, if The Paris City Hall is defined and it has a mayor, then it should also have a short possessive form such as *of [Paris]*.
* `checkRelations.php`: Checks that kinship relations are specified both ways, among other things.
* `checkStaticResources.php`: Reports orphan files that used to belong to static resources and, conversely, static resources that have no underlying file.
* `cleanupOldReviews.php`: Discards reviews that nobody addressed for a while.
* `computeLoyalties.php`: Recalculates politicians' loyalties to parties.
* `uploadCleanup.php`: Removes orphan uploaded files and unused files (i.e. files that have no references to them).

### Cron jobs

It is a good idea to have cron jobs for the scripts above. The scripts output relevant information to the standard output. Therefore, if you specify a moderator's email address in the cron file (`MAILTO=abc@def.com`), the moderator will receive emails when something needs attention.

The cronjob for the Romanian site currently contains:

```bash
0 5 * * * cd /srv/http/dignitas-shared/ && mysqldump --no-data dignitas > database-schema.sql && php /srv/http/dignitas.ro/scripts/exportSampleData.php > sample-data.json
5 5 * * * php /srv/http/dignitas.ro/scripts/checkLinksDomains.php --fix
6 5 * * * php /srv/http/dignitas.ro/scripts/checkPossessive.php
7 5 * * * php /srv/http/dignitas.ro/scripts/checkRelations.php
8 5 * * * php /srv/http/dignitas.ro/scripts/checkStaticResources.php --fix
9 5 * * * php /srv/http/dignitas.ro/scripts/cleanupBans.php
10 5 * * * php /srv/http/dignitas.ro/scripts/cleanupOldReviews.php
11 5 * * * php /srv/http/dignitas.ro/scripts/computeLoyalties.php
12 5 * * * php /srv/http/dignitas.ro/scripts/uploadCleanup.php
```