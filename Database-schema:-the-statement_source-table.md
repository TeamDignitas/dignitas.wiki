A `statement_source` is a web page attesting the existence of the statement.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`statementId` | Statement to which the source belongs. Matches `statement.id`.
`url` | URL of the web page.
`rank` | Manual sort order of sources for a statement (1-based integer).
