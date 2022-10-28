AlmaLinux Build System supports different architectures such as x86_64, aarch64, ppc64le and s390x. 

AlmaLinux Build System consists of the following components:
* [**Build System's Master Service**](https://github.com/AlmaLinux/build-system) interacts via [API](https://github.com/AlmaLinux/albs-web-server) interface with UI and CLI tools. It's responsible for maintaining builds, assigning them from a queue to the Build Node, the Test System, the Sign Node, and gathering build results. 
* [**Build Node**](https://github.com/AlmaLinux/albs-node) sends requests to the Master Service and receives Build Tasks to build packages. After being built these packages are kept as artifacts at the [**Artifact Storage**]((https://build.almalinux.org/pulp/content/builds/AlmaLinux-8-x86_64-22-br/)). 
* [**Test System**](https://github.com/AlmaLinux/alts) sends a request and receives Test Tasks (builds) to test built packages from Artefact Storage. Test System test packages via Test Nodes (eg. Docker or OpenNebula with different architectures) and send test artifacts or test logs and reports back to Artifact Storage.
* [**Sign Server**](https://github.com/AlmaLinux/albs-sign-node) sends a request and receives sign tasks to sign packages with our PGP key. It takes unsigned packages from Artifact Storage and puts them back signed.
* **Release System** sends a request and receives release tasks to upload signed packages to public repositories.
* [**Git Server**](git.almalinux.org) sends updates via API to Master Service. It does it with the help of two services: [gitea-listener](https://github.com/AlmaLinux/gitea-listener) and git-cacher

<img align="center" src="https://github.com/AlmaLinux/build-system/blob/master/images/Build-System-Diagram.jpg">

You can find more information about AlmaLinux Build System and each component in the [AlmaLinux Build System project](https://github.com/AlmaLinux/build-system) on GitHub.

## How to deploy a build system locally?

**Requirements**:
* Ansible version is 2.10 or newer
* Ansible community.docker collection
    * Install roles and collections: `ansible-galaxy install -r requirements.yml`.

### Deploying

These are guide steps on how to deploy AlmaLinux Build System on a VM or build nodes. More details can be found in [ALBS Deploy project](https://github.com/AlmaLinux/albs-deploy).

* Copy `vars.yml.tmpl` to `vars.yml` and fill all items in the new file
* Call command `ansible-playbook -i inventories/one_vm -vv --ask-become-pass -u <user> -e "@vars.yml" playbooks/albs_on_one_vm.yml`, if you want to deploy ALBS to one VM
* Call command `ansible-playbook -i inventories/separate_build_node -vv --ask-become-pass -u <user> -e "@vars.yml" playbooks/albs_with_separate_build_node.yml -t build-node-deploy`, if you want to deploy ALBS with separate build node
* Call command `ansible-playbook -i inventories/separate_build_node -vv --ask-become-pass -u <user> -e "@vars.yml" playbooks/build_node_systemd_service.ym`l, if you want just to deploy systemd service of ALBS build node

### Development

These guide steps describe possible options for users who want to develop AlmaLinux Build System on their VM and work on some modifications. More details can be found in [ALBS Deploy project](https://github.com/AlmaLinux/albs-deploy).

#### A new service's config

* Add template to `roles/dev_deploy/templates` for config of a service. The name of file should be as `<name_of_target_config_file>.j2`
* Add description of a config to `roles/dev_deploy/defaults/main/configs.yml`

#### A new directory

* Add description to `roles/dev_deploy/defaults/main/common.yml`

#### A new docker container

* Add new description of a container's docker image to `roles/dev_deploy/defaults/main/docker_images.yml`
* Add new description of a docker container to `roles/dev_deploy/defaults/main/docker_containers.yml`

## Help Wanted

* Python and JavaScript Developers are needed to improve UI/UX
* Add ability to run test VMs in different clouds (AWS, Azure, etc.)
* Add ability to use external repositories for testing scenarios (e.g. LTP for kernel, CentOS tests for different packages, OpenQA, etc.)


More information about Build System SIG and how to contact its members is on the [Almalinux Wiki](https://wiki.almalinux.org/sigs/Build-System.html).

For more help and assistance, or if you want to discuss anything, you are very welcome on [AlmaLinux Chat on Mattermost](https://chat.almalinux.org) and [SIG/Build System](https://chat.almalinux.org/almalinux/channels/build-system) chat channel. Please, report all bugs to the [AlmaLinux Build System project](https://github.com/AlmaLinux/build-system). 