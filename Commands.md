# `zen:diagnose`

If you would like to get a detailed report of the diagnostic checks you can manually run `zen:diagnose`.

Example output:
```
$ php artisan zen:diagnose
+--------------------------------------------------+--------+-----------------------------------+
| Diagnostic                                       | Result | Details                           |
+--------------------------------------------------+--------+-----------------------------------+
| Meletisf\Zen\Diagnostics\EnvFileExists           | passed |                                   |
| Meletisf\Zen\Diagnostics\AppKeyExists            | passed |                                   |
| Meletisf\Zen\Diagnostics\EnvironmentIsProduction | failed | APP_ENV is not set to production! |
| Meletisf\Zen\Diagnostics\DebugIsOff              | failed | APP_DEBUG is on!                  |
+--------------------------------------------------+--------+-----------------------------------+
The Application is unhealthy :(
```