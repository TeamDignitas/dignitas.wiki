A `user` is a person using our website.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`nickname` | User's password (not necessarily unique)
`email` | User's email address (unique)
`password` | User's password.
`imageExtension` | Extension of the profile picture file. If empty, the user has no profile picture. Otherwise, there should exist a file on the shared drive under `img/user/%{id}.%{imageExtension}`.
`aboutMe` | Self-description of the user. Markdown format.
`reputation` | Reputation earned by the user.
`lastSeen` | Timestamp of the last sighting of the user on our website.
