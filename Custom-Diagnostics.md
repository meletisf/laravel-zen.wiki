You can write custom diagnostics that best fit your use case of this package. Each test is a class which has a single method called `check()` and which should always return boolean, designating whether the diagnostic has failed or passed.

Here is the code for the `AppKeyExists` diagnostic. Based on that you can create your own. Do not forget to add them in the `zen.checklist` array inside the `zen.php` config file.

```php
<?php

namespace Meletisf\Zen\Diagnostics;

use Meletisf\Zen\Core\ZenCheckAbstract;
use Meletisf\Zen\Interfaces\DiagnosticInterface;

class AppKeyExists extends ZenCheckAbstract implements DiagnosticInterface
{
    protected $message = 'APP_KEY is not set!';

    /**
     * Check if the APP_KEY is set.
     *
     * @return bool
     */
    public function check(): bool
    {
        if (config('app.key') == null) {
            return false;
        }

        return true;
    }
}
```

If you create a diagnostic that you would like to share, do not hesitate to make a pull request :) 