# Server

The Server sits and waits for clients to connect; provides facilities for [[Users|User]] to create new [[Bots|Bot]]; edit, save and load existing [[Bots|Bot]]; test [[Bots|Bot]]; and enter the [[Arena||Arena]] to compete against other [[Users'|User]] [[Bots|Bot]].

## User stories:

- I want to access a web site that shows me a simple splash screen. 
- From that screen, I may [load an existing](#load-existing-bot) [[Bot|Bot]] or [create a new](#create-new-bot) [[Bot|Bot]].

### Load Existing Bot
- I'm asked to Log In using Auth0, if I haven't done so already.
- Once authenticated, I'm shown a list of the [[Bots|Bot]] I've previously saved (if any), plus any [[Bots|Bot]] with `public = true`.
- I choose a [[Bot|Bot]], and the Editor is loaded with that [[Bot's|Bot]] code.
- The Dirty flag is set to false.
- I proceed to [edit the](#edit-bot) [[Bot|Bot]].

### Create New Bot
- I'm asked to give the [[Bot|Bot]] a name.
- The Editor is loaded with blank code for a new [[Bot|Bot]].
- The Dirty flag is set to false.
- I proceed to [edit the](#edit-bot) [[Bot|Bot]].

### Edit Bot
- I see a three-pane view similar to Code.org: preview canvas on the left, available code blocks in the middle, and [[Bot|Bot]] code on a canvas on the right. There are buttons to [Load](#load-existing-bot), [Save](#save-bot), [Test](#test), [Stop](#stop), [Start Over](#start-over) and [Enter Arena](#enter-arena).
- If the Dirty flag is false, the [Save](#save-bot) button is disabled. Otherwise, the [Save](#save-bot) button is enabled.
- If the code canvas is not blank, and a [Test](#test) is not currently running, the [Test](#test) button is enabled.
- If a [Test](#test) is currently running, the [Stop](#stop) button is enabled.
- I may drag and drop blocks from the available code blocks in the middle onto the code canvas on the right. Changes to the code canvas sets the Dirty flag to true.
- I may drag blocks off of the code canvas to delete them. Changes to the code canvas sets the Dirty flag to true.
- I may clock on blocks and elements within blocks to edit them. Changes to the code canvas sets the Dirty flag to true.
- If the [Test](#test) button is enabled, I may click it to have the [[Bot|Bot]] run on the preview canvas on the left. While the [Test](#test) is running, the [Test](#test) button is disabled and the [Stop](#stop) button is enabled.
- When I click on the [Load](#load-bot) button: if the Dirty flag is true, I'm asked if I want to [Save](#save-bot) the current [[Bot|Bot]], or discard it.
- When I click on the [Save](#save-bot) button: if the Dirty flag is true, my [[Bot|Bot]] is saved for later and the Dirty flag is set to true.
- If a [Test](#test) is running and the [Stop](#stop) button enabled, I may click on the [Stop](#stop) button.

### Save Bot
- I'm asked to Log In using Auth0, if I haven't done so already.
- I'm asked if I would like to make my [[Bot|Bot]] public (`public = true`) or private (`public = false`).
- If a [[Bot|Bot]] with the same name owned by me exists, I'm asked if I would like to Overwrite that [[Bot|Bot]] or give my current [[Bot|Bot]] a different name.
- At any point I may click the Cancel button, which will exit the Save process without changing anything.
- If I Save my [[Bot|Bot]], the Dirty flag will be set to false.

### Test
- If the Dirty flag is true, I am asked if I would like to [Save](#save-bot) my [[Bot|Bot]] before testing.
- I will see my [[Bot|Bot]] run its code in the preview canvas until I click the [Stop](#stop) button.
- While the test is running, I am not able to click any buttons other than [Stop](#stop), nor can I edit anything on the code canvas.

### Stop
- When I click the Stop button, the Test will stop running; the Stop button will become disabled; the Test, Load, Save and other buttons become enabled as per their usual rules; the code canvas may be edited.

### Start Over
- The [[User|User]] is asked to confirm his/her selection.
- If confirmed, an unmodified version of the current [[Bot|Bot]] (including something with blank code, if creating a new [[Bot|Bot]]) is loaded. The Dirty flag is set to false.

### Enter Arena