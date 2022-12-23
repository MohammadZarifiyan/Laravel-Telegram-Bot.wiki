To install package in your project run following command in your project root folder.
```shell
composer require mohammad-zarifiyan/telegram
```

Then add following variable to your `.env` file.
```dotenv
TELEGRAM_API_KEY=
```

If you would like to publish config file run the following command. (Optional)
```shell
php artisan vendor:publish --provider="MohammadZarifiyan\Telegram\Providers\TelegramServiceProvider" --tag="telegram-config"
```