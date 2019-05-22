A `password_token` is a random string sent to a user in an email to help the user reset their password.

Column | Description
------ | -----------
`id` | Unique numeric ID.
`userId` | User that receives the token. Matches `user.id`.
`token` | Random string of letters and numbers. The user will receive it via email.
