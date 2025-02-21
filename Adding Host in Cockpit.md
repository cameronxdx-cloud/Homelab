\[Machine to be Managed\]

yum install cockpit\*

systemctl start cockpit

systemctl status cockpit

\[Server\]

Open cockpit on an existing cockpit server in your web browser typically <https://IP_ADDRESS>

Sign in using the root or admin user you created during initial configuration of linux. 

Click on the drop down menu in the upper left hand corner. It'll have the Username@Hostname or IP Address of the current system.

Click Add New Host.

Host: IP_ADDRESS_OF_SECONDARY_MACHINE_RUNNING_COCKPIT 

(Do not copy and paste from a web browser without removing https/http first.)

Username: USERNAME_WITH_ADMIN_OR_ROOT_PERMS