## Requirements

1. A user should be able to "invite" a user by email address into the system / a group. This user may or may not already have an account on the system
2. The user who is invited should be provided access to the group specified
3. The user who is invited should not automatically be affiliated with the tenant to which they were invited if they did not already have an account
4. The user who is invited should not be automatically provided full "Logged In" access to the tenant two which they were added
5.  If the user does not already have an account, there should be a way that this user can be created such that it does not have affiliation with existing institutional tenants

## Strategies

### Strategy 1: Leverage existing Tenant->User model of tenant owning a user

* Establishing the User:
    * If the user exists with that email address, simply add them to the group
    * If the user does not exist with that email address, create a user account in the tenant that is specified to "own" that email domain
    * If the user does not exist and no tenant "owns" the email domain, create a user in a designated "Guest" or "Rest of the World" tenant



