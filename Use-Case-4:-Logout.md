## Description

A user is able to log out.

## Actors

* Software
* User

## Prerequisites

* User has a valid account.
* Use Case 3 has been run for that user.

## Steps

1. The User navigates to a page with a logout button (page layouts TBD).
1. The User clicks on the logout button.
3. The Software logs the User out, destroying the appropriate session tokens.

## Alternates


## Expected Result

1. The user will be logged out, and can only access the public status pages (Use Case 1)

## Notes

All login and security functionality is provided by the [rodauth-rails](https://github.com/janko/rodauth-rails) gem.
