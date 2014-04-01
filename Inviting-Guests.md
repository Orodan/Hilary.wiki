## Requirements

1. A user should be able to "invite" a user by email address into the system / a group. This user may or may not already have an account on the system
2. The user who is invited should be provided access to the group specified
3. The user who is invited should not automatically be affiliated with the tenant to which they were invited if they did not already have an account
4. The user who is invited should not be automatically provided full "Logged In" access to the tenant two which they were added
5.  If the user does not already have an account, there should be a way that this user can be created such that it does not have affiliation with existing institutional tenants

## Strategies

### Strategy 1: Leverage existing Tenant->User model of tenant owning a user

* Establishing the User
    * If the user exists with that email address, simply add them to the group
        * A fundamental challenge with the current model is that email addresses are not unique and the user management model can force users to have multiple accounts in the system
    * If the user does not exist with that email address, create a user account in the tenant that is specified to "own" that email domain
    * If the user does not exist and no tenant "owns" the email domain, create a user in a designated "Guest" or "Rest of the World" tenant

* Providing access to the group
    * The link that the user clicks on in the email will have an expiring token on it. That token will reference data in the database that indicates the user being added and the target group to add them to
    * If the user who authenticated is not the same as the user being added, no one should be added. However, if this happens the token should not be deleted. The user should be able to try again until they are able to authenticate as the proper user or until the token expires

* **Pros**:
    * The user is not affiliated with the tenant of the user who invited them
    * The user does not gain access to all "logged in" items
    * Quicker to implement

* **Cons**:
    * The user has no workflow to become affiliated with a tenant afterward. To be a part of another tenant afterward, they must create a new account
    * The user will never be able to gain full "loggedin" access to the target tenant in this workflow
    * User will have to become fully "public" in order for those from the target tenant to discover them
    * Since users can have a user profile per tenant, users can have multiple profiles and therefore email addresses cannot be unique. When inviting, which account to grant access to the group?

### Strategy 2: Separating users from tenants, establishing global user accounts with unique email

#### Implementation Steps

1. Rather than configure an auth provider from a strategy in config admin, administrators can create "Configured Authentication Providers" from the strategies available, which can become "accessible" for all tenant administrators
    * E.g., One globally configured "Raven" provider, "Georgia Tech" provider, "Google" provider, "Twitter" provider that all tenants can use to grant access to users to their tenant
    * Tenant Administrators can then specify "All users who can authenticate with <My Configured Auth Provider> can log in to my tenant"
        * Optionally, a tenant administrator from The Fold could specify "Only these selected IDs from the Raven authentication provider can log in to my tenant"
        * "All users from the 'Marist CAS' provider can access The Fold, as well as these select accounts from 'Cambridge Raven'"

2. Rather than a user account and their email being scoped to a single tenant, a user profile is globally unique and has an "Affiliation" to a tenant, and an email address cannot be re-used
    * The user may specify many tenant affiliations provided they can authenticate with one of the tenant's configured authentication providers
    * When a user adds a tenant as an affiliation, they then gain access to "Logged In" resources of that tenant
        * To add a tenant as an affiliation, the user must map an external id to their account that has access to the target tenant (if they've already mapped an ID that has access, no authentication workflow is necessary)
        * If the user's profile is "Logged In", adding an affiliation to a tenant grants users of that tenant access to view their profile / follow them, etc... Therefore, adding an affiliation should probably be a conscious act of the user and not something done without the user's consent
    * The user may select a single "Primary Affiliation", which only drives the tenant name that shows up under search

3. The user can map additional external accounts to their OAE account in their user account management
    * The user can access their account management through any tenant UI that they have access to log in to
    * The user specifies to associate a new ID to their account, and then proceeds through that provider's authentication workflow which will result in a callback to OAE. Upon successful authentication, the external ID is mapped to their account and that ID will no longer be able to be mapped to another account

4. There could exist an "Everyone in the World" tenant that allows access to all providers. Therefore if a user maps a GMail ID to their account, they can always log into the "Rest of the World" tenant with GMail and update their account information

#### Applying to "Inviting Guests"

* Resolving the invited user
    * The user can be resolved reliably VIA their email address. If exists, simply add that user as a member of the group
        * If the user has an identity in some authentication provider that has access to the tenant, they can optionally specify the tenant as an affiliation, otherwise they cannot gain 'Logged In' access to any resources of the inviting tenant. Similar to the current tenancy model
    * If the user does not exist, the user is directed to a page where they can select an institution that they belong to and authenticate with one of their provider's
        * If their email domain matches one of an institution that has an existing tenancy, that tenant will be the default displayed with an option to authenticate using one of their available providers
        * If their email domain does not match, the default will be the "Rest of the World" tenant and its available authentication providers
        * This implies it is some kind of "Where Are You From?" page that can show a default tenancy

* **Pros:**
    * The user can now be reliably identified by their email address
    * The user can now operate in multiple contexts as a "Logged In User" without having to maintain multiple user accounts, and have full control over which tenants they "belong" to
        * Good for the use-case of Community Tenants such as The Fold who likely don't have their own user provider, but could provide access to users VIA GMail, and users who already have accounts in other tenants can be affiliated without
    * There exists a workflow for a user to be created in one context (e.g., Rest of the World), and then switch affiliation later when a tenant for their organization becomes available
    * Allows ability to provide access for users from other providers that the tenant doesn't necessarily "own"

* **Cons:**
    * This is a large chunk of work that is working toward use-cases in the system other than Inviting Guests, probably best to be split into iterations that first cover the functionality that would be needed to satisfy "Inviting Guests" requirements
    * Significant UX implications on user management. Would be important for the simple 1-account case that there isn't additional complexity added for a user
    * Might not be feasible to have inviting guests wait for this kind of work, and the Pro's might be questionable
