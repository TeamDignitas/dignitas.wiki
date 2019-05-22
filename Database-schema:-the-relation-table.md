A `relation` is a connection between two entities.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`fromEntityId` | Entity on one end of the relation. Matches `entity.id`.
`toEntityId` | Entity on the other end of the relation. Matches `entity.id`.
`startDate` | Beginning date of the relation. Empty if unknown.
`endDate` | End date of the relation. Empty if unknown or if the relation is ongoing.
`rank` | Manual sort order of relations for an entity (1-based integer).
