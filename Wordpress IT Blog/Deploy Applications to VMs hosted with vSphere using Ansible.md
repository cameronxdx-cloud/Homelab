### Step-by-Step Guide

#### Step 1: Set Up the Ansible Controller

The Ansible controller is the machine (e.g., a Linux server or your local machine) where you run Ansible commands. We’ll use a Linux environment as implied by your prompt (ansible@ansible-controller).

1. **Access Your Linux Machine**:
    - Log in to your Linux machine (e.g., Ubuntu, CentOS) as the ansible user or a user with sudo privileges.
    - Example: `ssh ansible@<ansible-controller-ip>`
    - If you’re using a local Linux machine or VM, open a terminal.
2. **Install Ansible**:
    - Ensure Ansible is installed. On Ubuntu, run: `sudo apt update sudo apt install ansible -`y
    - Verify Ansible installation: `ansible --version` Output should show the Ansible version (e.g., ansible [core 2.15.0] or similar).
3. **Install Python Dependencies**:
    - Install pip3: `sudo apt install python3-pip -y _# Ubuntu_` `sudo`

#### Step 2: Create the Project Directory

You need a directory to store the Ansible playbook, inventory, and requirements files.

1. **Create the Directory**:
    - Create a directory called ansible_projects in the ansible user’s home directory: `mkdir ~/ansible_projects` `cd ~/ansible_projects`

#### Step 3: Create the Requirements File (requirements.yml)

The requirements.yml file specifies the Ansible collections needed, including community.vmware for vSphere tasks.

1. **Create requirements.yml**:
    - Use nano to create the file: `nano requirements.yml`
    - Copy and paste the following content (exactly as you provided):
    - —  
        collections:  
        – name: community.vmware
    - Save and exit:
    - Press Ctrl+X to exit.

#### Step 4: Create the Inventory File (inventory.yml)

The inventory file defines the Windows VM and vSphere host details. Since you didn’t share the contents of inventory.yml, we’ll create one with placeholders that you can customize.

1. **Create inventory.yml**:
    - In the ansible_projects directory, create the file: bash `nano inventory.yml`

```
---
all:
  children:
    windows:
      hosts:
        192.168.50.93:
          ansible_connection: winrm
          ansible_winrm_transport: ntlm
          ansible_user: administrator
          ansible_password: *****
          ansible_winrm_port: 5985


```

#### Step 5: Create the Playbook (windows_esxi_playbook.yml)

The playbook will manage the Windows VM on ESXi/vSphere and install applications, mirroring the structure of your provided windows_esxi_playbook.yml.

1. **Create windows_esxi_playbook.yml**:
    - In the ansible_projects directory, create the file: bash`nano windows_esxi_playbook.yml`
    - Copy and paste the following content:

```
- name: Install applications on Windows servers and workstations
  hosts: windows
  become: no
  tasks:
    - name: Check if Chocolatey is installed
      win_shell: choco --version
      register: choco_installed
      ignore_errors: yes

    - name: Install Chocolatey if not present
      when: choco_installed.rc != 0
      win_shell: |
        Set-ExecutionPolicy Bypass -Scope Process -Force;
        [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072;
        iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
      args:
        executable: powershell.exe

    - name: Install specified packages using Chocolatey
      win_chocolatey:
        name: "{{ item }}"
        state: present
ansible@ansible-controller:~/ansible_projects$ nano windows_esxi_playbook.yml

  GNU nano 7.2                                                                  windows_esxi_playbook.yml
- name: Install applications on Windows servers and workstations
  hosts: windows
  become: no
  tasks:
    - name: Check if Chocolatey is installed
      win_shell: choco --version
      register: choco_installed
      ignore_errors: yes

    - name: Install Chocolatey if not present
      when: choco_installed.rc != 0
      win_shell: |
        Set-ExecutionPolicy Bypass -Scope Process -Force;
        [System.Net.ServicePointManager]::SecurityProtocol = [System.Net.ServicePointManager]::SecurityProtocol -bor 3072;
        iex ((New-Object System.Net.WebClient).DownloadString('https://community.chocolatey.org/install.ps1'))
      args:
        executable: powershell.exe
```

- Save and exit (Enter, Ctrl+X)

#### Step 6: Configure the Windows VM

The Windows VM must be configured for Ansible to manage it via WinRM.

1. **Access the Windows VM**:
    - Log in to the Windows VM via vSphere Console, RDP, or another method.
2. **Enable WinRM**:
    - Open PowerShell as Administrator on the Windows VM.
    - Run the following commands to enable WinRM: powershell`winrm quickconfig` `winrm set winrm/config/service '@{AllowUnencrypted="true"}'` `winrm set winrm/config/service/auth '@{Basic="true"}'`
    - This allows Ansible to connect using basic authentication over HTTP. For production, consider enabling HTTPS and certificate-based authentication.
3. **Verify Network Access**:
    - Ensure the Windows VM’s firewall allows WinRM (port 5985): powershell`netsh advfirewall firewall add rule name="Allow WinRM" dir=in action=allow protocol=TCP localport=5985`
    - From the Ansible controller, test connectivity: `ansible -i inventory.yml windows -m win_ping` If successful, you’ll see a pong response. If it fails, check the IP, credentials, or firewall settings.

## Step 7: Run the Playbook

**Run the Playbook**:

- Execute:

```
ansible-playbook -i inventory.yml windows_esxi_playbook.yml
```