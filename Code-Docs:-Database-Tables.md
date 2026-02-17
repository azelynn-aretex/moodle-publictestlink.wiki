All tables are prefixed with `local_publictestlink_`.

View the [install.xml](https://github.com/azelynn-aretex/moodle-publictestlink/blob/main/db/install.xml) for the concise definition of each table.

# `quizcustom`
This table stores additional custom options for quizzes.

| Field | Type | Description |
|-------|------|-------------|
| id | INT(10) | Primary key |
| quizid | INT(10) NN | Foreign key to `quiz.id` |
| ispublic | INT(1) NN | Public access flag (0 = disabled, 1 = enabled) |

# `shadowuser`
This table stores all shadow users (non-users) that are logged in.

| Field | Type | Description |
|-------|------|-------------|
| id | INT(10) | Primary key |
| email | CHAR(200) NN | User's email |
| firstname | TEXT NN | User's first name |
| lastname | TEXT NN | User's last name |
| timecreated | INT(10) NN | User creation time |

# `quizattempt`
This table stores all quiz attempts.

| Field | Type | Description |
|-------|------|-------------|
| id | INT(10) | Primary key |
| shadowuserid | INT(10) | Foreign key to `shadowuser.id`. The user attached to this attempt. |
| questionusageid | INT(10) NN | Foreign key to `question_usages.id` |
| quizid | INT(10) NN | Foreign key to `quiz.id` |
| state | CHAR(20) NN | State of the attempt. `inprogress` / `submitted` |
| timestart | INT(10) NN | Attempt's start time. |
| timeend | INT(10) NN | Attempt's end time. `null` if attempt is still in progress. |

# `session`
Stores all session information by non-users.

| Field | Type | Description |
|-------|------|-------------|
| id | INT(10) | Primary key |
| shadowuserid | INT(10) NN | Foreign key to `shadowuser.id`. The user attached to this attempt. |
| token | CHAR(64) NN | The hashed token used to login to the system. |
| expireson | INT(10) NN | Expiry date of the session. |
| lastaccessedon | INT(10) NN | Date when the session was last accessed. |
| isrevoked | INT(1) NN | Determines if the session is logged out (`1` = yes, `0` = no) |

# `linktoken`
Stores information about public links.

| Field | Type | Description |
|-------|------|-------------|
| id | INT(10) | Primary key |
| token | CHAR(64) NN | The unhashed token used as the `token=` value for the link. |
| quizid | INT(10) NN | Foreign key to `quiz.id` |
| timecreated | INT(10) NN | Link creation time |