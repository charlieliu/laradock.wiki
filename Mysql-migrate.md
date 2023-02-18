php artisan migrate
* Step 1. Check your docker is working `docker-compose ps`
![截圖 2022-09-16 下午2 20 39](https://user-images.githubusercontent.com/5226435/190570300-5443fd29-2626-4862-8451-206a04a41fd0.png)
* Step 2. Find **laradock_mysql_1**
* Step 3. Check Mysql connection
* Step 4. Enter the container `docker-compose exec workspace bash`
* Step 5. Use command `php artisan make:migration create_xxx_table` create file
* Step 6. Find **database/migrations/Date_create_xxx_table.php** and edit your file
* Step 7. migrate your Mysql `php artisan migrate`
* Step 8. Check Mysql DB
* Step 9. Rollback your migration `php artisan migrate:rollback --step=1`

php artisan migrate and create model
* Step 1. Create your model and migration `php artisan make:model XXX --migration`
* Step 2. Check files on **app/Models/xxx.php** and **database/migrations/Date_create_xxx_table.php**