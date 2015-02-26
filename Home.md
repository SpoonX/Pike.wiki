## Brain farts
These are brain farts I had about this project and didn't want to forget.

### To figure out
* How to talk to the API. the solution in `bridge` is alright.
* Sockets or XHR. Is there any "live" going on? On the other hand, live means I can send events for maintenance etc.

### Stack (this one's a bitch)
* Real templates? Use [Rivets](http://rivetsjs.com/) because, binding.
* Require.js compiled with almond. Set this up properly first!
* ^ On second thought, perhaps I should re-visit browserify.
* Fuck IE 9 and lower. Use zepto.
* Let's give [gulp](http://gulpjs.com/) a go.
* Bootstrap 3 (try using mixins to keep set of deps minimal).

### Initialisation
* First check for `sx_identity_token`.
* If exists, load all scripts needed from CDN.

### Editing
* Log in on central system.
* Modular structure. Think it through. Look at other component based libraries.
* Simple front-end editing.
* Clean, small amount of options.
* Saving sends entire page over the wire.

### Keep in mind
Keep in mind that system will contain analytics etc at some point. So for now we can send the user to the website to start editing, but at some point there will be a dashboard.