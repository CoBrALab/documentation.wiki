# Purpose
This wiki will explain how you can share files with other Alliance Canada users in a secure and efficient manner.

## Accessing Nextcloud
Information on Nextcloud can be found [here](https://docs.alliancecan.ca/wiki/Nextcloud). 
The dashboard can be accessed directly [here](https://nextcloud.computecanada.ca/index.php/apps/dashboard/).
You will need to log on with your compute canada (scinet/trillium/alliancecan) credentials.

## Uploading content
You can upload files or folders from the dashboard with the `+ New` button at the top of the screen (see screenshot below). Otherwise, you can upload a file using curl from the terminal: 
```
[name@server ~]$ curl -k -u <username> -T <filename> https://nextcloud.computecanada.ca/remote.php/webdav/
``` 

<img width="900" height="450" alt="Image" src="https://github.com/user-attachments/assets/e6d55b16-f11b-4929-9b51-f276335fc2ae" />

## Sharing content
To share files with someone who has an Alliance Canada account, click on the `+ Person` icon at the right of the file name:

<img width="1301" height="47" alt="Image" src="https://github.com/user-attachments/assets/f0e1fb7a-f7a1-4b35-b664-18c3c58fc141" />

In the text box below "Internal shares" type the name, email address, or Compute Canada username of the person you would like to share with. You can also copy the "Internal link" and share this with them. 

To share with someone who doesn't have an account, add their email under "External shares" or create and share a public link. 
