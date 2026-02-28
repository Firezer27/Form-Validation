# Form Validation

## This registration form will have these fields:

    - Full Name
    - Email Address
    - Password
    - Confirm Password

## Requirements & Features Side by Side

### 1. FullName Name Field

#### Requirements — what must be true:

- The field must not be empty
- The value must not be only whitespace (spaces don't count as a name)
- The name must be at least 2 characters long
- The name must not exceed 50 characters
- The name must only contain letters and spaces (no numbers or special characters like @, #, 1, 2)

#### Features — what the user sees and experiences:

- When the user clicks into the field and leaves without typing anything, a red error message appears below saying "Full name is required"
- When the user types only spaces, the same error appears — spaces alone are rejected
- When the user types only 1 character, an error appears saying "Name must be at least 2 characters"
- When the user types a number or special character, an error appears saying "Name must contain letters only"
- When the user types a valid name, the field border turns green and the error disappears
  The error message appears below the input field in red text
  The input field border turns red when invalid, green when valid

### 2. Email Address Field

#### Requirements — what must be true:

- The field must not be empty
- The value must contain exactly one @ symbol
- There must be at least one character before the @ symbol
- There must be a domain after the @ (like gmail, yahoo)
- There must be a dot and extension after the domain (like .com, .org)
- The extension must be at least 2 characters long (so .c alone is invalid)
- No spaces are allowed anywhere in the email

#### Features — what the user sees and experiences:

- When the field is empty and the user leaves it, an error appears: "Email address is required"
- When the user types something without an @ symbol, an error appears: "Please enter a valid email address"
- When the user types "user@" with nothing after it, the same invalid error shows
- When the user types "user@gmail" with no extension, the error still shows
- When the user types a valid email like "john@gmail.com", the field turns green
- Validation triggers when the user leaves the field (on blur), not on every keystroke — this avoids annoying the user while they're still typing

### 3.Password Field

#### Requirements — what must be true:

The field must not be empty
The password must be at least 8 characters long
The password must contain at least one uppercase letter (A–Z)
The password must contain at least one lowercase letter (a–z)
The password must contain at least one number (0–9)
The password must contain at least one special character (like !, @, #, $)
The password must not exceed 64 characters

#### Features — what the user sees and experiences:

When empty on blur, an error shows: "Password is required"
When less than 8 characters, an error shows: "Password must be at least 8 characters"
A password strength indicator shows below the field — Weak, Medium, or Strong — and updates as the user types in real time
Weak means only 1–2 requirements met, Medium means 3–4, Strong means all met
The strength bar changes color: red for weak, orange for medium, green for strong
A show/hide password toggle icon sits inside the field so the user can reveal what they typed
When all requirements are met, the field border turns green

### 4. Confirm Password Field

#### Requirements — what must be true:

The field must not be empty
The value must exactly match what was typed in the password field
Matching is case-sensitive ("Password1!" and "password1!" do not match)

#### Features — what the user sees and experiences:

When the field is empty on blur, an error shows: "Please confirm your password"
When the value does not match the password field, an error shows: "Passwords do not match"
If the user goes back and changes the original password field, the confirm field re-validates automatically and updates its error state
When the values match, the field turns green and shows a checkmark
