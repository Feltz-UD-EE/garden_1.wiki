## Description

A user is able to log in.

## Actors

* Software
* User

## Prerequisites

* User has a valid account.

## Steps

1. The User navigates to a page with a login button (page layouts TBD).
1. The User clicks on the login button.
1. The User enters email and password.
1. The Software logs the User in, creating the appropriate session tokens.

## Alternates

Step 3: If the User enters incorrect credentials, an error message is displayed and the User is prompted to try to log in again.

## Expected Result

1. The user will be logged in, and can access all pages (Use Cases 2, 7, 8)

## Notes

All login and security functionality is provided by the [rodauth-rails](https://github.com/janko/rodauth-rails) gem.
