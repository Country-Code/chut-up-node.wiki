# Fields
## fullname
* required
* minLength : 2
* maxLength : 20

## email
* type: String,
* required: true,
* unique: true,
* match: /^[^\s@]+@[^\s@]+\.[^\s@]+$/