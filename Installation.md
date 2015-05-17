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