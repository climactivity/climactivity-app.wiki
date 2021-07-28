# Current Prototype implementation
### How to OAuth

![A very helpful diagram](https://lucid.app/publicSegments/view/a8de9ee5-8034-4f81-a20b-34de540f20c5/image.png)

* Implements OAuth-Flow between a WP-Server running [this plugin](https://wp-oauth.com/) and the Nakama Backend 
* Nakama-Backend reads WP-User Data and updates the nk user record with the wp user as  `user.custom_id` and saves the access token in the users storage engine collection



## Limitations/Problems

* Reveals a serverkey in the redirect-url 
* no real control over the response after hitting the authentication rpc-hook on nk site, only responds with json like `{"payload": message}`

## Open Questions

* Should the client communicate with Wordpress directly for some calls or route everything through NK? 
   * in the second case we need a lot more rpc endpoints... 
* We probably need an API-Gateway between WP and NK (to hide the server key in the redirect url and control the return page after authenticating 
    * API-Gateway could be a microservice or maybe just nginx-config if we feel brave (would be good for scaling/automated deployment later on)

# Network<->App data exchange

* Read Badges from [buddypress-user-badges](https://buddydev.com/plugins/buddypress-user-badges/) and map that to in app things 
* Network should be the single source of truth regarding the users social graph, so group/friend data needs to be imported from BuddyBoss api
* App->Network tbd

 