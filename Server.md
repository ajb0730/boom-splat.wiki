# Server

The Server sits and waits for clients to connect; provides facilities for [[Users|User]] to create new [[Bots|Bot]]; edit, save and load existing [[Bots|Bot]]; test [[Bots|Bot]]; and enter the [[Arena||Arena]] to compete against other [[Users'|User]] [[Bots|Bot]].

## User stories:

- I want to access a web site that shows me a simple splash screen. 
- From that screen, I may [load an existing](#load-existing-bot) [[Bot|Bot]] or [create a new](#create-new-bot) [[Bot|Bot]].

### Load Existing Bot
- I'm asked to Log In using Auth0, if I haven't done so already.
- Once authenticated, I'm shown a list of the [[Bots|Bot]] I've previously saved (if any), plus any [[Bots|Bot]] with `public = true`.
- I choose a [[Bot|Bot]], and the Editor is loaded with that [[Bot's|Bot]] code.
- I proceed to [edit the](#edit-bot) [[Bot|Bot]].

### Create New Bot
- I'm asked to give the [[Bot|Bot]] a name.
- The Editor is loaded with blank code for a new [[Bot|Bot]].
- I proceed to [edit the](#edit-bot) [[Bot|Bot]].

### Edit Bot
- I see a three-pane view similar to Code.org: preview canvas on the left, available code blocks in the middle, and [[Bot|Bot]] code on a canvas on the right. There are buttons to [Load](#load-existing-bot), [Save](#save-bot), [Test](#test), [Stop](#stop), [Start Over](#start-over) and [Enter Arena](#enter-arena).
- If the code canvas is blank, the [Save](#save-bot) button is disabled. Otherwise, the [Save](#save-bot) button is enabled.
- If the code canvas is not blank, and a [Test](#test) is not currently running, the [Test](#test) button is enabled.
- If a [Test](#test) is currently running, the [Stop](#stop) button is enabled.
- I may drag and drop blocks from the available code blocks in the middle onto the code canvas on the right.
- I may drag blocks off of the code canvas to delete them.
- I may clock on blocks and elements within blocks to edit them.
- If the [Test](#test) button is enabled, I may click it to have the [[Bot||Bot]] run on the preview canvas on the left. While the [Test](#test) is running, the [Test](#test) button is disabled and the [Stop](#stop) button is enabled.
- 

### Save Bot

### Test

### Enter Arena