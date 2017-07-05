# Basics of MARCC
## Logging in
shell command
`$ ssh [userid]@gateway2.marcc.jhu.edu`

## Running Jobs  
To queue the job  
`$ sbatch script-name`  
To view the jobs in the queue  
`$ squeue -u [userID]`  
To cancel a job  
`$ scancel job-id`  

## Interactive Processing
`$ interact-usage`  

## Storing and accessing data
Users can access their data through a CIFS/SMB mount, or copy it across the network using secure copy (scp) or rsync from within a Linux/Mac/Cygwin terminal. A simple scp command from a terminal would be  
`$ scp sourcedir/filename.ext [userid]@gateway2.marcc.jhu.edu:/home/[userid]/targetdir/`  
To transmit more than a few files at a time, we recommend using rsync, which only transfers the differences between files if partial data already exists at the target file system.

For large transfer files ( > 1 GByte) please use Globus Connect through the transfer node marcc#dtn2.

## Mounting file systems via sshfs
Please use this option only if  needed. Different file systems can be mounted to your local desktop or workstation using libfuse/sshfs. Make sure you install the proper version according to your local OS (Mac, Windows, or Linux). Here is an example to mount “scratch” on a Mac desktop:

`my-mac. mkdir MYMountPoint`  
`my-mac> sshfs -p 22 userid@dtn2.marcc.jhu.edu:/scratch/users/userid ~/MYMountPoint -oauto_cache,reconnect,defer_permissions,noappledouble,negative_vncache,volname=myVolname`

