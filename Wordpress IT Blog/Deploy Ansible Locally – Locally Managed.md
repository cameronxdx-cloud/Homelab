## Prerequisites:

To follow this tutorial, you will need:

- **One Ansible Control Node**: The Ansible control node is the machine we’ll use to connect to and control the Ansible hosts over SSH. Your Ansible control node can either be your local machine or a server dedicated to running Ansible, though this guide assumes your control node is an Ubuntu 20.04 system running on an ESXi virtualized environment.

### Why This Matters:

Ansible is a powerful automation tool that allows you to manage multiple servers or local systems efficiently. By setting up a control node, you centralize the management process, making it easier to deploy configurations, install software, and manage updates across your infrastructure. Using an Ubuntu 20.04 system on ESXi ensures you have a stable, virtualized environment to test and deploy Ansible locally.

## Step 1 — Installing Ansible

In this example, I have a Ubuntu Server running on ESXi.

```
sudo apt update
sudo apt-add-repository ppa:ansible/ansible
sudo apt install ansible
```

### Explanation:

- **sudo apt update**: This command refreshes the package lists for the Ubuntu system, ensuring you have the latest information about available software packages. This is a critical first step to avoid installing outdated versions.
- **sudo apt-add-repository ppa:ansible/ansible**: This adds the Ansible Personal Package Archive (PPA) to your system. The PPA provides the latest Ansible version, which might not be available in the default Ubuntu repositories, ensuring you get updated features and bug fixes.
- **sudo apt install ansible**: This installs Ansible on your control node. Once installed, Ansible will be ready to execute playbooks and manage hosts, forming the foundation of your automation setup.

After running these commands, verify the installation by checking the Ansible version: ansible –version. This should display the installed version (e.g., Ansible 2.9.x or higher), confirming a successful setup.

## Step 2 – Enable SSH

```
sudo apt install openssh-server
sudo systemctl status ssh
sudo systemctl start ssh
sudo systemctl enable ssh
sudo ufw allow OpenSSH
```

### Explanation:

- **sudo apt install openssh-server**: Installs the OpenSSH server, which allows secure remote access to your Ubuntu control node via SSH. Ansible uses SSH to communicate with managed nodes, so this is essential for local or remote host management.
- **sudo systemctl status ssh**: Checks the current status of the SSH service to ensure it’s installed correctly. You should see an “active (running)” status if successful.
- **sudo systemctl start ssh**: Starts the SSH service immediately, enabling SSH connections right away.
- **sudo systemctl enable ssh**: Configures the SSH service to start automatically on boot, ensuring it’s always available for Ansible or manual access.
- **sudo ufw allow OpenSSH**: Opens the necessary firewall port (default is 22) for SSH traffic. This ensures your control node can be reached securely while maintaining firewall protection.

After this step, test SSH connectivity by running ssh localhost from the same machine or ssh <user>@<ip> from another machine to confirm the setup works.

## Step 3 – Setting Up the Inventory File

```
sudo nano /etc/ansible/hosts
```

### Explanation:

- **sudo nano /etc/ansible/hosts**: Opens the Ansible inventory file in the nano editor. The inventory file lists the hosts (e.g., your local machine or other servers) that Ansible will manage. For a locally managed setup, you might add localhost ansible_connection=local to manage the control node itself. Save and exit (Ctrl+O, Enter, Ctrl+X) after editing.
- **Why?**: The inventory file tells Ansible which machines to target. A basic entry might look like:

![](http://100.27.68.157/wordpress/wp-content/uploads/2025/08/local.png)

```
ansible all -m ping
mkdir ~/ansible_projects
cd ~/ansible_projects
nano test_playbook.yml
```

**ansible all -m ping**: Runs a simple ping module against all hosts in the inventory to test connectivity. This confirms Ansible can communicate with the target hosts (e.g., localhost). A successful response (“pong”) indicates the setup is working.

**mkdir ~/ansible_projects**: Creates a directory in your home folder to store Ansible playbooks and projects, keeping your work organized.

**cd ~/ansible_projects**: Navigates into the newly created directory, setting it as your working space for Ansible files.

**nano test_playbook.yml**: Opens a new file in nano to create your first Ansible playbook. A playbook is a YAML file that defines automation tasks. For example, you might add:

![](http://100.27.68.157/wordpress/wp-content/uploads/2025/08/test-playbook.png)

```
ansible-playbook test_playbook.yml
```

Save and exit after writing.

**ansible-playbook test_playbook.yml**: Executes the playbook you created. This runs the defined tasks (e.g., printing a message) on the specified hosts, verifying your Ansible configuration.

![](http://100.27.68.157/wordpress/wp-content/uploads/2025/08/test-playbook-success.png)

```
htop
```

![](http://100.27.68.157/wordpress/wp-content/uploads/2025/08/htop.png)

**htop**: Launches the htop process viewer to monitor system resources. This is useful to check CPU and memory usage after running Ansible tasks, ensuring your system handles the workload efficiently.