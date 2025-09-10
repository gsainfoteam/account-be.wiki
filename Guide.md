# Client Registration

To use the Infoteam IdP, all services need to register themselves as a client of Infoteam IdP.  
The developers of the services can register their service in the client page of Infoteam IdP [link](https://idp.gistory.me/clients).  
<img width="463" height="944" alt="image" src="https://github.com/user-attachments/assets/cb4f6c05-1785-4814-b545-b5e2d9185d97" />  
After client registration, the developers can access the page above.  
The developer can obtain the service ID and secret on this page and configure the redirect URI, the ID token, and the scope, which is the information that the service will receive from the OAuth part.


# Use Oauth Part of IdP

To obtain the user's information through the Infoteam IdP, all services have to use the OAuth part of the IdP.

# Use ID token

To the convenience of client service and reduce the `/userinfo` api call, Infoteam IdP provides the OpenID service.