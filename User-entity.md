# Fields
### fullname
* required: true
* minLength: 2
* maxLength: 20

### email
* type: String
* required: true
* unique: true
* match: /^[^\s@]+@[^\s@]+\.[^\s@]+$/

### password
* type: String
* required: true
* minlength: 2

### image
* type: String
* default: https://icon-library.com/images/anonymous-avatar-icon/anonymous-avatar-icon-25.jpg

### isAdmin
* type: Boolean,
* default: false
* matching: 1 => true; otherwise => false

