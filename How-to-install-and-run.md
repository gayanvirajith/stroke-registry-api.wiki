Here are the step by step instruction to install `Stroke Registry API`. Prior to these steps you should setup the environment as mention on [server requirement](https://github.com/gayanvirajith/stroke-registry-api/wiki/Requirements) page.

## Download & project setup

1. Clone the repository by having `git clone https://github.com/gayanvirajith/stroke-registry-api.git`.
2. Change directory to repository root.
3. In your terminal type: `composer install` to install Laravel & vendor requirements.
4. Next type: `bower install` to install all front components.

## Database configuration

### Setup on local environment

1. Find your computer `hostname`. 

  - If you are linux or mac user like me, you could easily find your 
`hostname` by typing `hostname` as a command in your terminal.
  - If you are a fan of windows, I recommend to read this [guide](http://windows.microsoft.com/en-us/windows/find-computer-name#1TC=windows-7) from Microsoft.  

2. Open the `{project root}/bootstrap/start.php` try to find/modify the method `detectEnvironment` with `hostname`. See the following example of mine.
 ```
 $env = $app->detectEnvironment(array(

	'local' => array('homestead', 'gayan-HP-ENVY-15-Notebook-PC'),

 ));
 ```  
3. Open the {project root}/app/config/local/database.php and configure your `mysql` configuration here.

4. Create `mysql` database as you configured in above step & then it is done. 

## Up and run

1. Try to locate your terminal into project root.

2. Enter the command `php artisan serve` which is PHP's built-in web server to preview your app.

3. Open the address [http://localhost:8000](http://localhost:8000) in your browser and you should see the system up and running.
