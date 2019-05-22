A `statement` is a declaration made by an entity.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`summary` | Short summary of the statement, fit for display in a table of statements. Plain text format.
`context` | Surrounding context of the statement and more information about the situation. Markdown format.
`goal` | What specifically a good answer should attempt to assess. Plain text format.
`userId` | User who created this statement record. Matches `user.id`.
`entityId` | Entity that made this statement. Matches `entity.id`.
`dateMade` | Date when this statement was made (`YYYY-MM-DD`).
`score` | Score of the statement. This is redundant and can be computed as a sum of votes, but is cached for speed.
