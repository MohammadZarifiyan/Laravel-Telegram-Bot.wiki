There are serveral useful middlewares that protect your application from receiving unwanted Telegram updates.

# `chat-type`
You can specify the type of conversation that caused the Telegram update.

The types of conversations in Telegram are as follows:
- `private`
- `group`
- `supergroup`
- `channel`
## Example
In the example below we only receive updates that caused in a **private** conversation with the bot.

The `api.php` file:
```injectablephp
use MohammadZarifiyan\Telegram\Services\Update;
use Illuminate\Support\Facades\Route;

Route::post('telegram-update', function (Update $update) {
    // Handle Update
})
    ->middleware('chat-type:private')
    ->name(
        config('update-route')
    );
```

# `update-type`
You can specify which type of Telegram update you want to receive.

## Supported update types
Current supported updates are in the below:
- `message`
- `edited_message`
- `channel_post`
- `edited_channel_post`
- `inline_query`
- `chosen_inline_result`
- `callback_query`
- `shipping_query`
- `pre_checkout_query`
- `poll`
- `poll_answer`
- `my_chat_member`
- `chat_member`
- `chat_join_request`
## Example
In the example below we only receive **message** updates.

The `api.php` file:
```injectablephp
use Illuminate\Http\Request;
use Illuminate\Support\Facades\Route;

Route::post('telegram-update', function (Request $request) {
    // Handle Update
})
    ->middleware('update-type:message')
    ->name(
        config('update-route')
    );
```