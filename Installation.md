EVE Traders Handbook is a web-based application that runs on PHP5.4+ and MySQL. These instructions will walk you through how to get set up and running.

## Step 1: Setting up your environment

If you already have PHP and MySQL installed locally, or you intend to run ETH on a live server, you can skip to Step 2.

To run PHP/MySQL on your local machine, you will need to install either MAMP or XAMPP:

* [Download MAMP](https://www.mamp.info/en/downloads/) - recommended for Mac users
* [Download XAMPP](https://www.apachefriends.org/index.html) - recommended for Windows users

Follow the download and install instructions for your chosen platform. Installing these services allows you to run complex websites from your own computer.

Open MAMP/XAMPP and start the Apache and MySQL services running from the control panel.

## Step 2: Downloading EVE Traders Handbook

ETH lives here on GitHub. That means that you can 'check out' the code onto your own computer, and easily keep up-to-date with any bugfixes or improvements that are made to the source code.

To check out the application:

* Open your console and navigate to where you would like the app to live. It doesn't matter where you put it.
* Type `git clone git@github.com:matthewpennell/eve-traders-handbook.git` and hit Enter.
* This will connect to the GitHub site and download the application into a new folder named "eve-traders-handbook". It could take a few minutes on slower connections.

You now have a complete copy of the ETH application on your computer. If you ever want to update to the latest version of the code, all you have to do is go to the "eve-traders-handbook" folder and run `git pull`. This will pull down all changes that have been made since the last time you updated.

## Step 3: Getting it running

Open a web browser and go to `http://localhost:8888/`. You should see a blank page that says something like "Index of /". If you don't, make sure that Apache is running, and check the Preferences section of MAMP/XAMPP to see what port Apache is running on. If the Apache Port is set to something other than "8888", update it to be "8888" and save, then refresh the web page.

There are two methods for how to tell Apache where to look for ETH. You can either follow step 3a or 3b.

### Step 3a: Creating a symlink

To run the app under localhost, we need to create a symbolic link (symlink) from Apache's default location to where you downloaded the application.

* Open a console and navigate to the htdocs folder below the MAMP/XAMPP install.
* Create a symlink to the `/public` folder inside your copy of the ETH application. On OSX, you can do this by running `ln -s /path/to/app/eve-traders-handbook/public eve-traders-handbook`.

You can now open `http://localhost:8888/eve-traders-handbook/` to load the application!

### Step 3b: Creating a virtual host

Using a virtual host allows you to give the application its own fake URL. In a text editor, open up the virtual hosts file; on MAMP you can find it at `/Applications/MAMP/conf/apache/extra/httpd-vhosts.conf`. At the bottom of the file, add the following code:

    <VirtualHost *>
      ServerName eve-traders-handbook
      DocumentRoot "/path/to/app/eve-traders-handbook/public"
      DirectoryIndex index.php
      <Directory "/path/to/app/eve-traders-handbook/public">
        AllowOverride all
      </Directory>
    </VirtualHost>

Replace the paths above with the path to where you installed the application - but make sure you include the `/public` at the end! Save the file and restart Apache (stop and start the servers).

We also need to tell the browser where to find our new website. Open up the hosts file - on OSX it is at `/etc/hosts`, and on Windows it is usually at `C:\WINDOWS\System32\drivers\etc\hosts`. For other platforms, [Wikipedia has a handy list](http://en.wikipedia.org/wiki/Hosts_%28file%29#Location_in_the_file_system).

At the bottom of the list of entries, add your new site:

    127.0.0.1    eve-traders-handbook

Now you can open `http://eve-traders-handbook/` in a browser to load the application!

