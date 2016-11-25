**[Notifications](https://github.com/sshaw/itunes_store_transporter_web/tree/notifications) are currently under active development and have not been officially released**

Notifications allow one to configure emails that will be sent when an upload job completes. The subject and message fields of these notifications can contain [ERB](https://en.wikipedia.org/wiki/ERuby).
See the below table for the supported variables.

Variable | Type      | Description
---------|-----------|----------------
`job_id` | `String` | Job id
`job_package_path` | `String` | Absolute path to the package
`job_package_name` | `String` | Basename of `job_package_path`
`job_state` | `String` | Job's state
`job_created` | `Time` | Time the job was created
`job_completed` | `Time` | Time the job finished
`account_username` | `String` | Username of the package's iTunes Connect account
`account_shortname` | `String` | Shortname of the package's iTunes Connect account (can be `nil`)
`email_to` | `Array` | Recipient email addresses
`email_from` | `String` | Sender's email address
`email_reply_to` | `String` | Reply to email address (can be `nil`)
