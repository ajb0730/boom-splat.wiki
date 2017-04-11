# Server

The Server sits and waits for clients to connect; provides facilities for [[Users|User]] to create new [[Bots|Bot]]; edit, save and load existing [[Bots|Bot]]; test [[Bots|Bot]]; and enter the [[Arena||Arena]] to compete against other [[Users'|User]] [[Bots|Bot]].

## User stories:

- I want to access a web site that shows me a simple splash screen. 
- From that screen, I may load an existing [[Bot|Bot]] or create a new [[Bot|Bot]].
   - If I choose to Load an existing [[Bot|Bot]], I'm asked to Log In using Auth0.
   - Once authenticated, I'm shown a list of the [[Bots|Bot]] I've previously saved (if any), plus any [[Bots|Bot]] with `public = true`. 