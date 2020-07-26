Configuring Laravel Zen is fairly straight forward. By default the it exposes a new route at `/_health` which will respond with `200` if all diagnostics pass, or `500` if even 1 diagnostic fails.

# `zen.expose_default_routes` (bool)
This boolean will determine whether or not the routes will be published. If you are planning on creating your own controller to run the diagnostics, then you may want to set this to false.

# `zen.route` (string)
By altering this value you can overwrite in which route the controller will listen to. By default, Zen will respond to `/_health`

# `zen.checklist` (array)
In this array, you will add the diagnostics that you want to run. If you create your own classes, add them here. Check the page about custom diagnostics to learn more on how to create your own.

# `zen.abort_code` (int)
You have the option to overwrite the status code of the failed response. You are very unlikely to change this, but just in case you have to, you can.

# `zen.broadcast_events` (bool)
If for whatever reason you want to capture the diagnostics, you can listen to the following events:
+ Meletisf\Zen\Events\DiagnosticPassed
+ Meletisf\Zen\Events\DiagnosticFailed

These events are emitted every time a diagnostic is executed. Can you tern them off by setting this value to false.