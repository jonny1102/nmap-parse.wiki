nmap-parse supports some interaction with nessus via the JSON API. In order to run nessus commands, enter the nessus prompt by running `nessus` and then executing the `login` command. nmap-parse will then prompt for credentials and inform you if authentication was successful.

## Available Commands
* login
  * This will prompt the user for credentials in order to retreive the nessus API token
  * This is required to run any other nessus commands
* create
  * This will create a new nessus scan against the currently filtered hosts and port range
* download
  * This will export and download the specified nessus scan
* download_folder
  * This will export and download all scans within the specified nessus folder
* scans
  * This will show a summary of all scans currently within nessus

## `login` command
The `login` command must be run before any other commands will be successful. Below shows an example successful login:

![nessus login](https://user-images.githubusercontent.com/4865100/53426666-4a62f400-39df-11e9-8dd2-bd70419b2f7b.png)

## `create` command
The `create` command will create a new nessus scan with the targets and ports populated with the hosts which currently match the nmap-parse filters. This command simply creates the scan, it does not launch it. This command accepts 3 positional arguments which all support tab completion and one optional argument:
* -u / --user-policy
  * This optional flag specifies that you want to use a user policy as the scan template rather than one of the built-in templates
* policy
  * The user policy or built in template you want to use as the basis for the scan.
  * Tab completion is supported.
* folder
  * The nessus folder to save the scan to. Tab completion is supported. If the name specified does not match an existing folder, nmap-parse will attempt to automatically create it.
  * Tab completion is supported.
* name
  * The name for the new scan within nessus

Below is an example of the command:

![nessus create](https://user-images.githubusercontent.com/4865100/53427331-aa0dcf00-39e0-11e9-8b9f-f1cc9f304b15.png)

## `download` command
The `download` command will export the specified nessus scan within the specified nessus folder to the specified output directory. This command accepts 3 positional arguments which all support tab completion and one optional argument:
* format
  * The export format to use.
  * Available options: html, pdf, csv and nessus
  * Tab completion is supported.
* scan
  * The nessus scan to download. 
  * Tab completion is supported.
* output_directory
  * The directory to download the downloaded scan to

Below is an example of the command:

![nessus download](https://user-images.githubusercontent.com/4865100/53428177-3e2c6600-39e2-11e9-9a69-402acdde4430.png)

## `download_folder` command
The `download_folder` command will export all nessus scans within the specified nessus folder to the specified output directory. This command accepts 3 positional arguments which all support tab completion and one optional argument:
* folder
  * The nessus folder to save the scan to. 
  * Tab completion is supported.
* format
  * The export format to use.
  * Available options: html, pdf, csv and nessus
  * Tab completion is supported.
* output_directory
  * The directory to download the exported scans to
  * Tab completion is supported.

Below is an example of the command:

![nessus download_folder](https://user-images.githubusercontent.com/4865100/53427967-cf4f0d00-39e1-11e9-9465-d5e1c43329d2.png)

## `scans` command
The `scans` command will list all nessus scans. It requires no arguments. Below is an example of the command:

![nessus scans](https://user-images.githubusercontent.com/4865100/53428696-2bfef780-39e3-11e9-9c9a-1df025ecfff5.png)
