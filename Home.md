# Welcome to the FTP_HTTPmiddleware wiki
## Instrusctions
1. Put these files in your webserver
2. Configure how the webserver must reach the FTP server and which buffer folders use in `/includes/server_configs.php`
3. Login with your FTP credentials at `login.html`

## How does it work?
When asked to download a file or a directory, the webserver temporarily stores it in a folder (`TMP_DOWNLOAD_FOLDER_PATH`) before sending it over HTTP to the client. 
If it's a folder, the client will receive a .zip due to the limitations of sending a folder over HTTP.
Vice versa for uploads.

