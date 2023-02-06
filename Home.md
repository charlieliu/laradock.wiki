Welcome to Charlie's laradock-test wiki!

Let's setup docker and start coding :
* Step 1. Setup **docker** and **git** on your OS
* Step 2. Open your terminal try `git clone https://github.com/Laradock/laradock.git`
* Step 3. After download check files `ls -al` and enter folder `cd laradock`
* Step 4. Copy file `cp .env.example .env`
* Step 5. edit file `vim .env`
* Step 6. Find **APP_CODE_PATH_HOST=../** and change to **APP_CODE_PATH_HOST=../www**
* Step 7. Copy your hosts setting `cp -r nginx/sites/laravel.conf.example nginx/sites/laravel.test.conf`
* Step 8. Open your hosts setting `vim nginx/sites/laravel.test.conf`
* Step 9. Edit your hosts setting **root /var/www/laravel/public** change to **root /var/www/public**
* Step 10. Start docker service `docker-compose up -d nginx mysql phpmyadmin redis workspace php-worker`
* Step 11. Enter the container `docker-compose exec workspace bash`
* Step 12. Download Laravel code `composer create-project laravel/laravel --prefer-dist .`
* Step 13. Setup your OS hosts `vim /etc/hosts`
* Step 14. add `127.0.0.1 laravel.test`
* Step 15. Open your browser `http://laravel.test/`
* Step 16. Start coding

Git clone
* Step 1. git clone --no-checkout https://github.com/charlieliu/laradock.git www/www.tmp
* Step 2. mv www/www.tmp/.git www/
* Step 3. rmdir existing-dir/existing-dir.tmp
* Step 4. cd www
* Step 5. git reset --hard HEAD

References
* https://laradock.io/introduction/
* https://blog.wu-boy.com/2019/12/setup-laravel-environment-in-15-minutes/

Other references
* https://www.youtube.com/watch?v=3c-iBn73dDE
* https://stackoverflow.com/questions/2411031/how-do-i-clone-into-a-non-empty-directory
