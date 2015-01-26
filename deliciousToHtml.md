DESCRIPTION  

This script downloads an XML file from www.delicious.com and transforms it into HTML. It is how I make backups of my bookmarks. Eventually, this script is intended to become a tool used to synch Pocket and Delicious accounts and make a local backup in the form of a web page. 

USAGE  

To use the script make a delicious account (if you do not already have one) and add some bookmarks. Make sure the script is executable (if not run $sudo chmod +x deliciousToHtml.sh) and then type deliciousToHtml.sh. You will be prompted for your username and password. After entering your credentials, curl is used to download the XML file from Delicious and then awk is used to parse the XML file the information in HTML.  

NOTES  

All paths are hard coded as of the latest commit and there is no config file. The script will place backups in the current directory (not where the script is located) in a directory named ./delicious_backups. 


