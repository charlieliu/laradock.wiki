# Reference
* https://core.telegram.org/bots/api
* https://github.com/php-telegram-bot/core
* https://ithelp.ithome.com.tw/users/20132916/ironman/4418

## Install on Laravel
* https://github.com/php-telegram-bot/core/wiki/Install-on-Laravel

## SQL
* https://github.com/php-telegram-bot/core/blob/master/structure.sql

## After Install Doing Mysql migrate
* migrate your Mysql `php artisan migrate`

## Create artisan and Run it
* Step 1. `php artisan make:command TelegramBot`
* Step 2. Check and edit app\Console\Command\TelegramBot.php
* Step 3. Run TelegramBot.php protected $signature `php artisan TelegramBot:getUpDates`

## Create Queue
* Step 1. `php artisan queue:table`
* Step 2. `php artisan migrate`
* Step 3. `php artisan make:job TelegramBotNewChatMembersEvent`
* Step 4. Check and edit app\Jobs\TelegramBotNewChatMembersEvent.php

## Set multiple worker
* https://learnku.com/php/t/43015
* Step 1. create config
* Step 2. back to laradock
* Step 3. docker-compose up -d php-worker
* Step 4. check logs
```
[program:www-worker]
process_name=%(program_name)s_%(process_num)02d
command=php /var/www/artisan queue:work --sleep=3 --tries=3 --daemon
autostart=true
autorestart=true
numprocs=8
user=laradock
redirect_stderr=true
stdout_logfile=/var/www/storage/logs/worker.log
```
