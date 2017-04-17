Welcome to the SDD2016-2 wiki!

## To Init this repository
1. Install git from https://git-scm.com/book/en/v2/Getting-Started-Installing-Git
2. Open command line for Window, Terminal for OSX
3. Navigate to your project folder using `cd`
4. Run command `git init`
5. Run command `git clone -b develop https://github.com/barssala/SDD_2016_2.git`

## To migrate database
1. Navigate to folder flyway-4.1.2/conf
2. Open file flyway.conf by editor such as notepad++, sublime etc.
3. Change flyway.url, flyway.user, flyway.password to be your environment configuration
* flyway.url=jdbc:mysql://YOUR_HOST:YOUR_PORT/YOUR_DB (ex. flyway.url=jdbc:mysql://localhost:3310/sdd2016_2)
4. Open command line and navigate to project
5. Run command `cd flyway-4.1.2`
6. Test database connection by run command `./flyway info`
7. If the connection is success, you will see something like this

![](http://i.imgur.com/hl6o2.png)

8. If you do 7 successfully, run command `./flyway clean migrate`
9. Wait until it says Successfully, then check the database in your phpmyadmin


## To install Laravel
1. open command line and run `composer global require "laravel/installer=~1.1"`
2. Then run `composer install`
3. Rename file `.env.example` to be `.env`, also change the configuration in that file
4. Then run `php artisan key:generate`
5. Then run `php artisan config:clear`
6. Then run `php artisan serve`
7. For more information https://laravel.com/docs/4.2/quick
8. Try `http://localhost:8000/user/1`

# About MVC Laravel
1. Controllers file will be in folder `app/Http/`
2. Model files will be in folder `app/models/`
3. View files will be in folder `resources/views/`
4. Database configuration file will be in `config/database.php`
5. Routes file will be in `routes/web.php/`