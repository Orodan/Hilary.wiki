## Server to Server Integration

"Server to Server" (S2S) integration provides the ability for 3rd party applications to invoke actions on an OAE tenant in such a manner that they are not strictly scoped to the access of a particular user and are not necessarily performed *on behalf* of some particular user, but rather on behalf of an application.

The goals of a server-to-server integration strategy are the following:

1. Allow a global administrator the ability to provide a set of known and trusted applications for the system
2. Allow a tenant administrator to enable access for "trusted applications" and also define their own ad-hoc applications to perform actions and access data from OAE
3. Provide the ability for 3rd party systems to securely authenticate themselves with OAE to perform those actions
4. Provide a framework in which the actions and data 3rd party applications are able to gain access to are controllable by administrators

## 2-Legged OAuth (2LO)

S2S integration will be implemented using OAuth v2. 2LO is used to enable S2S integration with trusted services without requiring prior user consent, but rather can be given by the consent of an administrator. The workflow for 2LO is basically:

1. Administrator creates an entity ("Application") with the administration panel with a secret key
2. The Administrator selects the subset of actions it will allow the Application to perform
    a. "Post to users activity feeds"
    b. "Impersonate a User" (From here, possible user actions are delegated to the 3LO functionality as though the application was granted access by the user in a 3LO workflow)
3. The secret key is provided by the Administrator to the Application with which it can authenticate requests
4. At any time, the Administrator can remove the Application / change the key to revoke access for that key

The mechanics of implementing 2LO for OAE should keep into consideration parallel mechanics for 3-legged-oauth (3LO) in which a user explicitly grants permission for an external application to invoke actions on their behalf. 3LO is a desired workflow for other forms of integration. We can already see the parallel in functionality being introduced as we provide a 3rd party application access to "impersonate" a user VIA 2LO.

## Trusted Applications

Providing the ability for service providers (Global Administrator) to define trusted applications allows tenant administrators to enable access to external applications in such a way that the trust key is managed by a single source. It is possible that as a future requirement, the selection of actions that are possible to be granted are different when added as a "Trusted Application" by the global administrator, versus if they are added as an ad-hoc "Application" integration by a Tenant Administrator.

To create a Trusted Application, a Global Administrator will access the global administration panel, fill out a form that includes the application name. The Tenant Administrator will be able to "Generate" a trust key for the application, then provide that trust key to the 3rd party service to use for authentication. The Global Administrator will then be able to select the actions they wish for the Trusted Application to be able to perform.

The Tenant Administrator will be able to see the name of the Trusted Application in their administration panel, and they will be able to see the actions that the Trusted Application have been granted. However, they will *not* see the trust key that was configured by the Global Administrator. The Tenant Administrator will be able to enable or disable the Trusted Application integration for their tenant.
