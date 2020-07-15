This guide aims to document maintenance actions that require sysadmin skills. Please refer to [[Moderator guide]] for maintenance that can be performed by moderators from the web interface.

### Exporting sample data

If you export a sample dataset, then your developers can import it and quickly start hacking away.

Choose two publicly accesible URLs for the database schema and for the JSON data. Export the database schema and data with

```sh
mysqldump --no-data dignitas > /path/to/database-schema.sql
php /path/to/scripts/exportSampleData.php > /path/to/sample-data.json
```

Currently you don't have too much control over what is being exported. The system selects five statements with their answers, comments, entities, relations, tags and so forth.

To import the sample data, your developers will have to edit `Config.php` and point `DATABASE_SCHEMA_URL` and `SAMPLE_DATA_URL` to the above URLs. Then they can run

```sh
sudo php /path/to/scripts/importSampleData.php
```

This will wipe any locally saved data. The script is fairly informative about what it does and its command-line options.
