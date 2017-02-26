**EVE Traders Handbook** is a web-based application that runs on PHP5.4+ and MySQL. These instructions will walk you through how to get set up and running.

## Step 1: Setting up your environment

If you already have PHP and MySQL installed locally, or you intend to run ETH on a live server, you can skip to Step 2.

To run PHP/MySQL on your local machine, you will need to install either MAMP or XAMPP:

* [Download MAMP](https://www.mamp.info/en/downloads/) - recommended for Mac users
* [Download XAMPP](https://www.apachefriends.org/index.html) - recommended for Windows users

Follow the download and install instructions for your chosen platform. Installing these services allows you to run complex websites from your own computer.

Open MAMP/XAMPP and start the Apache and MySQL services running from the control panel.

## Step 2: Downloading EVE Traders Handbook

ETH lives [here on GitHub](https://github.com/matthewpennell/eve-traders-handbook/). That means that you can 'check out' the code onto your own computer, and easily keep up-to-date with any bugfixes or improvements that are made to the source code.

To check out the application:

* Open your console and navigate to where you would like the app to live. It doesn't matter where you put it.
* Type `git clone git@github.com:matthewpennell/eve-traders-handbook.git` and hit Enter.
* This will connect to the GitHub site and download the application into a new folder named "eve-traders-handbook". It could take a few minutes on slower connections.

If this step does not work (for example you might receive an error about [Permission denied (publickey)](https://help.github.com/articles/error-permission-denied-publickey/) - this means you need to fix the SSH key associated with your GitHub account) you may not be able to locally clone the repository in this way. Alternative options include:

* Install [GitHub Desktop](https://desktop.github.com/) and clone the app by clicking on the "Clone or Download" button on the [app homepage](https://github.com/matthewpennell/eve-traders-handbook); or
* Download [the .zip archive of the app](https://github.com/matthewpennell/eve-traders-handbook/archive/master.zip) and unzip it to a convenient location on your computer.

You now have a complete copy of the ETH application on your computer. If you ever want to update to the latest version of the code, all you have to do is go to the "eve-traders-handbook" folder and run `git pull`. This will pull down all changes that have been made since the last time you updated. (This process will not work if you downloaded the .zip archive. In that instance, you will need to re-download the .zip and overwrite the existing files with the new versions.)

## Step 3: Getting it running

Open a web browser and go to `http://localhost/` or `http://localhost:8888/`. Depending on your OS, you should either see a blank page that says something like "Index of /", or a welcome page for XAMPP. If you don't, make sure that Apache is running, and check the Preferences section of MAMP/XAMPP to see what port Apache is running on. If the Apache Port is set to something other than "8888" or "80", update it to be "8888" and save, then refresh the web page.

There are two methods for how to tell Apache where to look for ETH. You can either follow step 3a or 3b.

### Step 3a: Creating a symlink

To run the app in a folder under localhost, we need to create a symbolic link (symlink) from Apache's default location to where you downloaded the application. In OSX:

* Open a console and navigate to the htdocs folder below the MAMP/XAMPP install.
* Create a symlink to the `/public` folder inside your copy of the ETH application. On OSX, you can do this by running `ln -s /path/to/app/eve-traders-handbook/public eve-traders-handbook`.

For Windows, see [this article on creating symlinks](http://lifehacker.com/5496652/how-to-use-symlinks-in-windows). Alternatively simply copy the `eve-traders-handbook` folder into `C:\xampp\htdocs` (htdocs is where Apache serves different sites from).

You can now open `http://localhost:8888/eve-traders-handbook/` to load the application!

### Step 3b: Creating a virtual host

Using a virtual host allows you to give the application its own fake URL. In a text editor, open up the virtual hosts file; on MAMP you can find it at `/Applications/MAMP/conf/apache/extra/httpd-vhosts.conf`, while in XAMPP it will be at `C:\xampp\apache\conf\extra\httpd-vhosts`. At the bottom of the file, add the following code:

    <VirtualHost *>
      ServerName eve-traders-handbook
      DocumentRoot "/path/to/app/eve-traders-handbook/public"
      DirectoryIndex index.php
      <Directory "/path/to/app/eve-traders-handbook/public">
        AllowOverride all
      </Directory>
    </VirtualHost>

You may also have to uncomment a line above that reads `NameVirtualHost *:80`.

Replace the paths above with the path to where you installed the application - but make sure you include the `/public` at the end! Note that on Windows the DocumentRoot and Directory values will use Windows file structure, e.g. `C:\path\to\app\eve-traders-handbook\public`. Save the file and restart Apache (stop and start the servers).

We also need to tell the browser where to find our new website. Open up the hosts file - on OSX it is at `/etc/hosts`, and on Windows it is usually at `C:\WINDOWS\System32\drivers\etc\hosts`. For other platforms, [Wikipedia has a handy list](http://en.wikipedia.org/wiki/Hosts_%28file%29#Location_in_the_file_system).

At the bottom of the list of entries, add your new site:

    127.0.0.1    eve-traders-handbook

Save the hosts file (if you have trouble saving the file on Windows, [see this support article](https://support.microsoft.com/en-gb/kb/923947)). Now you can open `http://eve-traders-handbook/` in a browser to load the application!

## Step 4: Setting up the database

If everything has gone according to plan, you should now have a page that says "Whoops, looks like something went wrong." This is because we haven't told ETH what database to use.

Open `http://localhost:8888/phpMyAdmin/` (or `http://localhost/phpmyadmin/`) in a new tab. This is phpMyAdmin, a database management application that we will use to set up our data.

First we need to create a database to use. Go to the Databases tab and enter a name for your database in the "Create database" form. Choose `utf8_unicode_ci` for Collation and click Create.

Now we need some data. First, we'll grab all of the static data that CCP makes available - item names and descriptions, blueprint requirements, etc. Visit <https://www.fuzzwork.co.uk/dump/latest/> and download the following files:

* dgmTypeAttributes.sql.bz2
* eveIcons.sql.bz2
* industryActivityMaterials.sql.bz2
* industryActivitySkills.sql.bz2
* invCategories.sql.bz2
* invGroups.sql.bz2
* invMarketGroups.sql.bz2
* invMetaGroups.sql.bz2
* invMetaTypes.sql.bz2
* invTypeMaterials.sql.bz2
* invTypes.sql.bz2
* mapSolarSystems.sql.bz2
* mapRegions.sql.bz2

Now go to phpMyAdmin, select your new database, and go to the Import tab. Select each of the downloaded files in turn and import them (it doesn't matter what order they are imported).

(NB: If you are using a live server, you may find that the import script limits you to 2MB uploads - if any of the tables listed above are larger than that, they will fail to import. In that case, you could consider using a tool like [BigDump](http://www.ozerov.de/bigdump/) to stagger the upload/import of the data to your new database.)

Next we need to add the tables that are part of the ETH application. Still in phpMyAdmin's Import tab, select the `eth_database_setup.sql` file from the "eve-traders-handbook" folder. This will create all of the other tables used by the app; check that you now have tables named items, kills, profits, etc.

Now we have to make sure our app can connect to the database. In a text editor, open the file `app/config/database.php`. Scroll down to around lines 58-60 - these are the connection settings for your MySQL database. You should update the database, username and password values to match the name you gave your database, and the username and password you use to access it (if you have installed MAMP/XAMPP this will be the default install values; MAMP uses root/root and XAMPP uses root with an empty password).

Visit your app page again. The "Whoops..." message should have disappeared, and now you have the ETH application displayed!

## Step 5: Entering settings

Click on the Settings cog in the top-right of the page. First we need to enter an API key from EVE Online. This will allow the app to access your in-game character's invention skill levels, to calculate accurate T2 manufacture figures.

Click the link to visit the API site. A new tab will open with a pre-selected API setting - simply enter a name for the key, and tick the "No Expiry" checkbox before clicking Submit. On the next page, your new API Key ID and Verification Code are shown. Return to the ETH app and click to enter your API key details. Enter the Key ID and Verification Code in the top two fields, then click Save and Update. When the page reloads, you should see a list of your characters in the third field; select the one you plan to use for manufacturing.

Next, let's choose our home region. Start typing in the textbox to find your chosen region, and select it from the dropdown.

Now we are ready to choose which alliances to track. Start typing the name of your alliance in the box, and select it from the dropdown. You can select multiple alliances in this fashion. If you want to remove an entry, click on it in the list below the textbox.

Finally, do the same with regions in which you want to track losses.

When you are finished, click Save and Update. Click on the site name in the header to return to the main page.

## Step 6: Importing some kills!

Lastly, let's run the initial import of kills. Go to `http://localhost:8888/eve-traders-handbook/import/zkillboard`. After a few seconds (depending on how many systems you are monitoring) the result of the import will be displayed. Now return to the main page of your site to see the results; you should see a list of all the items that have been lost in your chosen systems by the alliances you are tracking. Try clicking on an item to load the detailed view below the main table, or selecting/deselecting categories from the list on the right.

Congratulations! You have successfully installed the EVE Traders Handbook! If you want to rely on manually importing losses you are finished; but if you'd rather automate the process of pulling data from zKillboard, proceed to Step 7.

## Step 7: Setting up regular kill imports

To automate the import of kill data, we will use a cron job. This is a way to schedule a piece of code to be executed at regular intervals - we are going to tell it to load the import page we used earlier every hour. Note that this means your computer must be on and running Apache/MySQL for the cron to run. On OSX you can use crontab:

* Open a console and type `crontab -e`. This will allow you to enter a new cron task using Vim.
* Press `i` to enter INSERT mode.
* Enter your new cron task. We want to call the import script once per hour, so type `0 * * * * /usr/bin/curl --silent --compressed http://localhost:8888/eve-traders-handbook/import/zkillboard`
* Hit Escape to exit insert mode, then type `ZZ` to save and exit Vim.
* To check your new task was saved correctly you can enter `crontab -l` (lowercase L).

On Windows you can use Windows Task Scheduler to achieve the same thing. See [this Stack Overflow article for instructions](http://stackoverflow.com/questions/24035090/run-cron-job-on-php-script-on-localhost-in-windows).

## Important Note: Patch updates

Whenever CCP releases a large patch (roughly every six weeks), there may be changes to the items and attributes in-game. This means that you will need to update your database tables so that the correct data is displayed.

After every patch, go to Step 4 above and re-download the listed files from <https://www.fuzzwork.co.uk/dump/latest/>, then re-import them into your database. No further changes should be necessary, although you may also want to empty the `profits` table to remove any cached and potentially incorrect information.