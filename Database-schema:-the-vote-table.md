A `vote` is a score of +1 or -1 given by users to statements and answers

Column | Description
------ | -----------
`id` | Unique numeric ID.
`user` | User who cast this vote. Matches `user.id`.
`value` | Value of the vote, that is +1 or -1.
`type` | Type of object that the vote refers to. Currently we can vote on _statements_ and _answers_.
`objectId` | ID of the object that the vote refers to. Matches `statement.id` or `answer.id` depending on `type`.
