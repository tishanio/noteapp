Install Ansible (Control Node)
👉 On Ubuntu/Debian
Bash
sudo apt update
sudo apt install ansible -y
👉 Verify installation
Bash
ansible --version
🖥️ 2. Prepare Target Server (Managed Node)
Make sure:
Target machine has SSH enabled
You know its IP address
Python is installed
Install Python (if not present)
Bash
sudo apt install python3 -y
🔑 3. Setup SSH Access (Passwordless Recommended)
On control node:
Bash
ssh-keygen
ssh-copy-id username@target_ip
Test:
Bash
ssh username@target_ip
📂 4. Create Inventory File
Create a file named hosts:
INI
[web]
192.168.1.10 ansible_user=ubuntu
📋 5. Test Connection
Bash
ansible -i hosts web -m ping
✔ Expected output:

"ping": "pong"
🌐 6. Create Ansible Playbook
Create file: deploy_web.yml
YAML
---
- name: Deploy Simple Web Application
  hosts: web
  become: yes

  tasks:
    - name: Install Apache
      apt:
        name: apache2
        state: present
        update_cache: yes

    - name: Start Apache Service
      service:
        name: apache2
        state: started
        enabled: yes

    - name: Deploy HTML Page
      copy:
        dest: /var/www/html/index.html
        content: |
          <html>
          <head><title>My Web App</title></head>
          <body>
          <h1>Welcome to My Ansible Deployed Web Server!</h1>
          <p>Deployment Successful 🚀</p>
          </body>
          </html>
▶️ 7. Run the Playbook
Bash
ansible-playbook -i hosts deploy_web.yml
🌍 8. Verify Deployment
Open browser and go to:

http://<target_ip>
You should see:

Welcome to My Ansible Deployed Web Server!
⚙️ 9. Optional Improvements
You can extend this by:
Using roles for better structure
Adding Nginx instead of Apache
Deploying Node.js / Flask app
Using templates (.j2) instead of static HTML
Ansible playbook

1}sudo apt update
sudo apt install ansible -y

2}ansible --version

3}sudo apt install openserver-ssh

3}ssh-keygen

4}create file: nano hosts

[local]
localhost ansible_connection=local

5}test ping: ansible -i hosts all -m ping

6}create yml: nano ping.yml

- name: Ping local
  hosts: all
  tasks:
    - name: Test ping
      ping:

7}run: ansible-playbook -i hosts ping.yml
