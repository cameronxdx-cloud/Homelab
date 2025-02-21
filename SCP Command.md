Use the SCP command in the following cases:

- Copying files from a [local host](https://phoenixnap.com/glossary/what-is-a-host) to a remote host.
- Copying files from a remote host to a local host.
- Copying files between two [remote servers](https://phoenixnap.com/servers/dedicated).

To understand this useful utility better, take a look at the following **scp**command examples.

### Copy a File from Local to Remote Server

In the example below, we copy a sample file from a local host to a remote server:

scp Desktop/sample_example.txt root@136.183.142.28:/home/remote_dir 

The command includes the following information:

- **Desktop/sample_example.txt**- The name of the file being copied and its location.
- [**root@136.183.142.27**](mailto:root@136.183.142.27)- The username and [IP address](https://phoenixnap.com/kb/how-to-find-ip-address-linux) of the remote server.
- **/home/remote_dir**- The location where to store the copied file.

<https://phoenixnap.com/kb/linux-scp-command#:~:text=SCP%20(Secure%20Copy%20Protocol)%20is,the%20cp%20(copy)%20command>. 

  

![image (3).png](.attachments.2740/image%20%283%29.png)