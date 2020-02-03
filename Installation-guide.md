**This page will help you setup pluck in no time. This page currently is suitable for the 4.7.x series of pluck, however it may work for older releases too.**

### Softaculous
If your webhost has [[Softaculous|http://www.softaculous.com/software/cms/Pluck]], use it! It's the most simple install for pluck there is. Softaculous is included with most webhosts that use CPanel and DirectAdmin. In case of uncertainty, refer to your webhost for more information.

If you don't have the option to install using Softaculous, follow the steps as described below.

### Download pluck
First, you have to download pluck. Please take a look at the [[download page|https://github.com/pluck-cms/pluck/releases]] here on GitHub for the latest version. Just download the **Source code** package (zip or tar.gz, to your liking).
Save it somewhere on your harddrive, and unpack it.

### Upload
After you unpacked the archive, you have to upload all the files to your webspace. In most cases, you can upload everything to the directory _public_html_.

<note tip>Please note that the name of the _public_html_ directory can vary depending on your server configuration. Other common names are _htdocs_ and _www_.</note>

### Run the installer
Pluck ships with a nice _installer_, which will help you setup pluck. Browse to your website with your favorite browser, and go to the page _requirements.php_. So if your domain is something like _site.com_, you will have to browse to _site.com/requirements.php_.

You will see a page that tells you whether your server meets all the requirements. Please make sure all the requirements are met, and then continue with the installation.

### Chmod the files
Because pluck has to save all its information in files (no database is needed), you will have to give pluck permission to edit files, and make new ones. This process is called **chmodding**.

The installer tells you to chmod some files and directories 777. This can often be done from within your FTP-application. You can check if all files and dirs are writable by clicking on _Refresh_, at the bottom of the page. If you don't know how to chmod, take a look at [[this page|http://www.stadtaus.com/en/tutorials/chmod-ftp-file-permissions.php]].

If you're sure every file and directory noticed is writable, click on _Proceed_.

### General information
Then, you have to enter some general information:

  * **email address**: your email address is only used for sending you emails with the contact form you can include in your pages.
  * **language**: choose which language you want pluck to use.
  * **password**: choose a password. You can use this password to login to the pluck administration center.

### Choose the title of your site
The installer will then ask you to choose a title for your website. This title will be displayed on every page, and it is very important you choose a title which is clear and recognizable.

Click on _Proceed_ after you filled in your title.

### Make your homepage
To finalize the installation, you will have to make a homepage. First you can enter the title of this page (something like _home_ is a good idea). After that you can edit the contents of the homepage.

When you are done, click _Proceed_.

### Done
Congratulations! You've just installed pluck. The installer will give you two links: one to your _website_, and another link to the _administration center_, where you can manage your website.

**Have fun with pluck!**