# On Windows Systems:
1. Download and Install [WinSCP](www.winscp.net/)
2. Run WinSCP and connect to username@login.hpc.arizona.edu
[[images/start.png]]
[[images/connect.png]]
[[images/login.png]]
3. From here you'll have the standard two-factor authentication process you normally go through
[[images/twofactor.png]]
4. Click the Up Directory icon (..) until you are in the root (/) directory.  
[[images/root.png]]
5. Proceed to enter /xdisk/_username_
6. Drag and Drop desired files and directories to your local machine
[[images/copying.png]]

# On Linux Systems:
1. Log into the hpc system using sftp  
`sftp username@login.hpc.arizona.edu`  
2. Using the get command, download desired files and directories.  Make sure to use the `-r` option for directories  
`get -t /xdisk/username/dem_eemt [Directory on Local System]`  
3. Exit sftp using the command  
`exit`
