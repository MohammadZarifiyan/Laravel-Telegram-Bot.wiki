# Payload
To send request to Telegram, you need to use something called **Payload**.

A payload contains the data you want to send to Telegram and also the method you want to use to send the data.
You must send payload as a request to Telegram using Telegram `execute` method.

## Generating payload
To generate a payload you have to run following command.
```shell
php artisan make:telegram-payload <PayloadName>
```
## Example
In the example below we send a message whenever a **message** update received in the bot private conversation.
```shell
php artisan make:telegram-payload SayHelloWorld
```
The `SayHelloWorld.php` file:

```php
<?php

namespace App\Telegram\Payloads;

use MohammadZarifiyan\Telegram\Facades\Telegram;
use MohammadZarifiyan\Telegram\Interfaces\Payload;

class SayHelloWorld implements Payload
{
    public function method(): string
    {
        return 'sendMessage';
    }
	
    public function data(): array
    {
        return [
            'chat_id' => Telegram::getUpdate()->input('message.from.id'), // User that sent the message to the bot
            'text' => 'Hello world!'
        ];
    }
}
```
The `api.php` file:
```php
use Illuminate\Support\Facades\Route;
use App\Telegram\Payloads\SayHelloWorld;
use MohammadZarifiyan\Telegram\Facades\Telegram;

Route::post('telegram-update', function () {
    $payload = new SayHelloWorld;
    
    Telegram::execute($payload);
})
    ->middleware([
        'chat-type:private',
        'update-type:message'
    ])
    ->name(
        config('telegram.update-route')
    );

```
**You can see available payload methods at https://core.telegram.org/bots/api#available-methods**

# Reply Markup
If you want to add a reusable reply markup to your payload, you need to create a **ReplyMarkup** class.

You can use the reply markup class in as many payloads as you want without writing reply markup content twice.

## Generating reply markup
Run the following command to generate a replay markup:
```shell
php artisan make:telegram-reply-markup <ReplyMarkupName>
```
Then you have to implement `MohammadZarifiyan\Telegram\Interfaces\HasReplyMarkup` interface into your payload.

The `replyMarkup` method should return reply markup class that you want to add to your payload data.

Also you can create a payload with `HasReplyMarkup` implemented by this command:
```shell
php artisan make:telegram-payload <PayloadName> --reply-markup
```
## Example
```shell
php artisan make:telegram-command MyKeyboard
```
The `MyKeyboard.php` file:
```php
<?php

namespace App\Telegram\ReplyMarkups;

use MohammadZarifiyan\Telegram\Interfaces\ReplyMarkup;

class MyKeyboard implements ReplyMarkup
{
    public function __invoke(): array
    {
        return [
            'resize_keyboard' => true,
            'keyboard' => [
                [
                    // This array contains a row
                    
                    [
                        // This array contains a column
                        'text' => 'top left button'
                    ],
                    
                    [
                        // This array contains a column
                        'text' => 'top right button'
                    ]
                ],
                [
                    // This array contains a row
                    
                    [
                        // This array contains a column
                        'text' => 'bottom left button'
                    ],
                    
                    [
                        // This array contains a column
                        'text' => 'bottom right button'
                    ]
                ]
            ]
        ];
    }
}
```
The `SayHelloWorld.php` file:

```php
<?php

namespace App\Telegram\Payloads;

use App\Telegram\ReplyMarkups\MyKeyboard;
use MohammadZarifiyan\Telegram\Facades\Telegram;
use MohammadZarifiyan\Telegram\Interfaces\HasReplyMarkup;
use MohammadZarifiyan\Telegram\Interfaces\Payload;

class SayHelloWorld implements Payload, HasReplyMarkup
{
    public function method(): string
    {
        return 'sendMessage';
    }
	
    public function data(): array
    {
        return [
            'chat_id' => Telegram::getUpdate()->input('message.from.id'), // User that sent the message to the bot
            'text' => 'Hello world!'
        ];
    }
    
    public function replyMarkup(): ReplyMarkup|string|null
    {
        return new MyKeyboard;
    }
}
```

# Data integration
You can merge a new data to the data inside your payload before executing the payload.

For this, you must give the new data as the second parameter to the execute method.

## Example
The `MyPayload.php` file:
```php
<?php

namespace App\Telegram\Payloads;

use MohammadZarifiyan\Telegram\Interfaces\Payload;

class MyPayload implements Payload
{
    public function method(): string
    {
        return 'sendMessage';
    }
	
    public function data(): array
    {
        return [
            'chat_id' => 1234567890,
            'text' => 'Hello world!'
        ];
    }
}
```
```php
use App\Telegram\Payloads\MyPayload;
use MohammadZarifiyan\Telegram\Facades\Telegram;

Telegram::execute(
    MyPayload::class,
    ['disable_notification' => true] // Merges into payload data
);
```
The final request body will look like this:
```php
[
    'chat_id' => 1234567890,
    'text' => 'Hello world!',
    'disable_notification' => true
]
```