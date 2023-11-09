| 💡 | Experience Level  | ⭐⭐⭐☆☆ |
|--- | --------- | --------|
| 📆 | Last modified | 2023-08-21 |

## About

This guide details how to deploy the AlmaLinux Build System locally and remotely. While a basic understanding of build processes and tools such as Ansible, Docker, or Python’s PIP is needed for successful deployment, we still encourage everyone interested to give it a try, as we aim for maximum accessibility. Developers and users of any level are invited to review and share feedback to help us improve this guide for everyone.

## Prerequisites

* **System requirements:**
    * RAM: 8GB is a minimum, but 16 GB is more recommended 
* **Software:** 
    * Ansible version is 2.10 or newer
    * Ansible community.docker collection
    * Docker
    * Docker compose V2
    * Python3
    * PyJWT==2.7.0
    * requests==2.25.1
* **Service account:**
    * name: albs
    * sudo: yes (NOPASSWD)
    * groups: wheel, docker
* **Other:**
    * Pre generated key pair for Immudb to use (if notarization is needed)

### OAuth App

GitHub OAuth Tokens are needed for authorization in AlmaLinux Build System. 
To get them you need to create an OAuth App in Github:
* Login to your GitHub account.
* Navigate to **Settings** > **Developer Settings** > **OAuth Apps**.
* Click **New OAuth App**.
* Fill in the form with the necessary details: 
    * Application Name - can be any
    * Homepage URL - `http://<Preferred hostname or IP address>:8080`
    * Authorization callback URL - `http://<Preferred hostname or IP address>:8080/api/v1/auth/github/callback`
    
  Here's an example of how it may look like:
 
  ![oauth-app](https://github.com/AlmaLinux/build-system/assets/87830789/9f4f399e-62a7-414b-89cf-ebe2adab33b8)

* Click Register application.
* When the app is registered, you will see your Client ID and Client Secret. Note them down, but keep them secure. You will need this data to deploy steps.

### `immudb` tokens

`immudb` tokens will be needed to deploy AlmaLinux Build System in the next steps. You can use the default ones or create your own via [immudb-wrapper](https://github.com/AlmaLinux/immudb-wrapper) or [immuadmin](https://docs.immudb.io/master/connecting/clitools.html#immuadmin) tool.
* immudb_username - Use the default username **immudb** or created one
* immudb_password - For the default user use the default password **immudb**, for created user - created pasword
* immudb_database - Use the default database name **defaultdb** or created one
* immudb_address - url in format `host:port` of immudb instance, the default port is 3322
* immudb_public_key_file - path of the public key to use

## Deploying AlmaLinux Build System

:exclamation: **Please, note, that if you are planning to contribute code, the following steps differ a little. Check the [Contribute](#contribute) part for more details.**
    
1. Clone the repository which contains deployment scripts:
   ```
   git clone git@github.com:AlmaLinux/albs-deploy.git
   ```
   
2. Switch to its directory:
   ```
   cd albs-deploy
   ``` 
3. Use your favorite text editor to create a file named `vars.yml` in this directory:
   ```
   vi var.yml
   ```   
4. Add a set of parameters into the `vars.yml` file:

     ⚠️ **This step depends on how you are deploying AlmaLinux Build System - on a local or on a remote machine**

     #### 4a Deploying on a local machine 

     You can add only the necessary default set of parameters or see the [albs-deploy](https://github.com/AlmaLinux/albs-deploy-internal/tree/master#what-else-vars-exist) repository to find more parameters:
 
     ```
     github_client: <GitHub OAuth App client id>
     github_client_secret: <GitHub OAuth App client secret>]
     frontend_baseurl: http://<Preferred hostname or IP address>:8080
     # Next parameters are needed for notarization. Without these parameters, a build will not be notarized (trusted). If you don't need notarization, just leave them empty as '': example _immudb_username: ''_.
     immudb_username: <immudb username to be used>
     immudb_password: <immudb password to be used>
     immudb_database: <immudb database name to be used>
     immudb_address: <url in format `host:port` of immudb instance, the default port is 3322>
     immudb_public_key_file: <path of the public key to use>
     ```
   
     #### 4b Deploying on a remote machine

     You can add only the necessary default set of parameters or see the [albs-deploy](https://github.com/AlmaLinux/albs-deploy-internal/tree/master#what-else-vars-exist) repository to find more parameters:
      
     ```
     github_client: <GitHub OAuth App client id>
     github_client_secret: <GitHub OAuth App client secret>]
     frontend_baseurl: http://<Preferred hostname or IP address>:8080 # it should contain IP address of the remote machine
     albs_address: <remote machine IP address>
     use_local_connection: false
     # Next parameters are needed for notarization. Without these parameters, a build will not be notarized (trusted). If you don't need notarization, just leave them empty as '': example _immudb_username: ''_.
     immudb_username: <immudb username to be used>
     immudb_password: <immudb password to be used>
     immudb_database: <immudb database name to be used>
     immudb_address: <url in format `host:port` of immudb instance, the default port is 3322>
     immudb_public_key_file: <path of the public key to use>
     ```

5. Now install ansible plugins:
   ```
   ansible-galaxy install -r requirements.yml
   ```
  
   During this step, according to [requirements.yml](https://github.com/AlmaLinux/albs-deploy/blob/master/requirements.yml) a galaxy roles and galaxy collection will be installed:
   
   ```
   Starting galaxy role install process
   - downloading role 'fail2ban', owned by ezamriy
   - downloading role from https://github.com/ezamriy/ansible-role-fail2ban/archive/v0.1.0.tar.gz
   - extracting ezamriy.fail2ban to /home/sonia/albs-deploy/roles/ezamriy.fail2ban
   - ezamriy.fail2ban (v0.1.0) was installed successfully
   Starting galaxy collection install process
   ```
6. Run the deployment. Please, note, that deployment of the AlmaLinux Build System for the first time can take up to several hours. 
   ```
   ansible-playbook -i inventories/one_vm -vv -u <user> -e "@vars.yml" playbooks/albs_on_one_vm.yml
   ```
   📃 The `ansible playbook` command requires a sudo password. If a sudo password is enabled for your user, you can add the `--ask-become-pass` flag to ask for it.

7. For the next steps, please, check the [Usage of AlmaLinux Build System](https://github.com/AlmaLinux/build-system/wiki/Deploy-on-local-and-remote-machines#usage-of-almalinux-build-system) part.

## Deploy for Contribute Purposes

📃 If you want to contribute - check the [albs-deploy](https://github.com/AlmaLinux/albs-deploy-internal) repository, [Contribution Guide](https://github.com/AlmaLinux/build-system/wiki/AlmaLinux-Build-System-Contribution-Guide) and [SIG/Build System Wiki Page](https://wiki.almalinux.org/sigs/Build-System.html) for _help wanter_ and other details.

If you are deploying AlmaLinux Build System to contribute code, please, check the following steps as they differ from deployment for local/remote machine usage.
    
1. Fork the repository which contains deployment scripts and then clone it:
   ```
   git clone git@github.com:<user>/albs-deploy.git
   ```
   
2. Switch to its directory:
   ```
   cd albs-deploy
   ``` 
3. Use your favorite text editor to create a file named `vars.yml` in this directory:
   ```
   vi var.yml
   ```    
4. You can add only the necessary default set of parameters or see the [albs-deploy](https://github.com/AlmaLinux/albs-deploy-internal/tree/master#what-else-vars-exist) repository to find more parameters:
     ```
     github_client: <GitHub OAuth App client id>
     github_client_secret: <GitHub OAuth App client secret>]
     frontend_baseurl: http://<Preferred hostname or IP address>:8080 # it should contain IP address of local or remote machine
     albs_address: <remote machine IP address> # this parameter is for deploying on a remote machine
     use_local_connection: false # this parameter is for deploying on a remote machine
     # Next parameters are needed for notarization. Without these parameters, a build will not be notarized (trusted). If you don't need notarization, just leave them empty as '': example _immudb_username: ''_.
     immudb_username: <immudb username to be used>
     immudb_password: <immudb password to be used>
     immudb_database: <immudb database name to be used>
     immudb_address: <url in format `host:port` of immudb instance, the default port is 3322>
     immudb_public_key_file: <path of the public key to use>
     ```

   Also, repositories are being overwritten with each deployment. If you want to keep your changes, you need to add the following parameters:
   ```
   use_already_cloned_repos: true
   local_sources_root: '' # folder with cloned repositories; can be empty if you clone sources from GitHub
   local_volumes_root: '' # folder with mounts for docker containers; can be empty if you clone sources from GitHub
   ```

5. Now install ansible plugins:
   ```
   ansible-galaxy install -r requirements.yml
   ```
   During this step, according to [requirements.yml](https://github.com/AlmaLinux/albs-deploy/blob/master/requirements.yml) a galaxy roles and galaxy collection will be installed:

   ```
   Starting galaxy role install process
   - downloading role 'fail2ban', owned by ezamriy
   - downloading role from https://github.com/ezamriy/ansible-role-fail2ban/archive/v0.1.0.tar.gz
   - extracting ezamriy.fail2ban to /home/sonia/albs-deploy/roles/ezamriy.fail2ban
   - ezamriy.fail2ban (v0.1.0) was installed successfully
   Starting galaxy collection install process
   ```
6. Run the deployment. Please, note, that deployment of the AlmaLinux Build System for the first time can take up to several hours. 
   ```
   ansible-playbook -i inventories/one_vm -vv -u <user> -e "@vars.yml" playbooks/albs_on_one_vm.yml
   ```
   📃 The `ansible playbook` command requires a sudo password. If a sudo password is enabled for your user, you can add the `--ask-become-pass` flag to ask for it.

7. For the next steps, please, check the [Usage of AlmaLinux Build System](https://github.com/AlmaLinux/build-system/wiki/Deploy-on-local-and-remote-machines#usage-of-almalinux-build-system) part.

## Usage of AlmaLinux Build System

1. To use AlmaLinux Build System navigate to _http://localhost:8080_ in the browser. You will find yourself in an unauthorized-user view of the AlmaLinux Build System. After the first deployment, it won't have any builds or other data.
   
   ![image](https://github.com/AlmaLinux/build-system/assets/87830789/c9b3fdbe-468c-42a2-937d-1aedb10e9455)
   
2. Click login in the side menu on the left. AlmaLinux Build System uses authorization via GitHub, so you'll need to enter your GitHub credentials. 
   
   📃  This is where your Client ID and Client Secret are needed, if you added them wrong, you will not be redirected back to AlmaLinux Build System after authorization.

3. After authorization,  you have to provide your user with the necessary rights to use AlmaLinux Build System. Run the following command on the machine you are using to deploy:
   ```
   docker exec -it albs_web_server_1 bash -c 'env/bin/python3 scripts/manage_users.py --email <user-email> --team AlmaLinux_team --superuser --verify'
   ```
4. Check the [AlmaLinux Build System Guide](/AlmaLinux/build-system/wiki/AlmaLinux-Build-System-Guide-for-Authorised-Users) to learn how to use AlmaLinux Build System. 

5. Don't forget to clean up your docker environment after usage.
    
    📃 If you want to have a completely clean Build System with the new deployment, clean both the docker containers used for deployment and the `albs-deploy` directory.

## Troubleshooting and Getting Help

* Run the `ansible-galaxy collection install ansible.posix` if you encounter the following error during the deployment: 
   ```
   ERROR! couldn't resolve module/action 'synchronize'. This often indicates a misspelling, missing collection, or incorrect module path.
   ```
* If you are running a DEB-based system, check the [albs-deploy](https://github.com/AlmaLinux/albs-deploy-internal) repository as you may find some useful commands there.
* Make sure you haven't forgotten about docker [post-installation steps](https://docs.docker.com/engine/install/linux-postinstall/).

For more help and assistance, or if you want to discuss anything, you are welcome on [AlmaLinux Chat](https://chat.almalinux.org/almalinux/channels/town-square) on Mattermost and [SIG/Build System chat](https://chat.almalinux.org/almalinux/channels/build-system) channel.

### Reporting issues

Please, report all bugs to the [AlmaLinux Build System project](https://github.com/AlmaLinux/build-system#reporting-issues-and-track-the-progress).