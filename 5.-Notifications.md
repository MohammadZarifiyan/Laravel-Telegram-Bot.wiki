To send a notification by Telegram you have to do these steps:

1 - Add following method to your notifiable model.
```php
public function routeNotificationForTelegram($notification)
{
    // return telegram id
}
```

2 - Add `telegram_id` column to your notifiable table migration.

3 - Return `telegram` channel from your notification `via` method.
```php
public function via($notifiable)
{
    return ['telegram'];
}
```

4 - Add `toTelegram` to your notification class and return a your notification payload class.
```php
public function toTelegram($notifiable)
{
    // return payload
}
```

# Example

In the example below we send _hello_ to all users.

```php
use App\Models\User;
use Illuminate\Support\Facades\Notification;

$users = User::all();

Notification::send($users, HelloNotification::class);
```

The `User.php` file:
```php
<?php

namespace App\Models;

use Illuminate\Database\Eloquent\Model;
use Illuminate\Notifications\Notifiable;

class User extends Model
{
    use Notifiable;

    protected $fillable = [
        'telegram_id'
    ];

    protected $casts = [
        'telegram_id' => 'integer'
    ];

    public function routeNotificationForTelegram($notification)
    {
        return 'telegram_id';
    }
}
```

The `HelloNotification.php` file:
```php
<?php

namespace App\Notifications;

use App\Telegram\Payloads\HelloPayload;
use Illuminate\Notifications\Notification;

class PaymentPaidNotification extends Notification
{
    public function via($notifiable)
    {
        return ['telegram'];
    }

    public function toTelegram($notifiable)
    {
        return HelloPayload::class;
    }
}
```

The `HelloPayload.php` file:
```php
<?php

namespace App\Telegram\Payloads\HelloPayload;

use MohammadZarifiyan\Telegram\Interfaces\Payload;

class HelloPayload extends Payload
{
    public function method(): string
    {
        return 'sendMessage';
    }

    public function data(): array
    {
        return [
            'text' => 'Hello'
        ];
    }
}
```
