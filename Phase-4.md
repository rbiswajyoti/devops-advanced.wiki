Install Docker on EC2
Step 13 — Add Docker's official repository
Run these commands one at a time in your EC2 SSH terminal.
13.1 Install prerequisite packages
sudo apt install -y ca-certificates curl


13.2 Create the key directory
sudo install -m 0755 -d /etc/apt/keyrings


13.3 Download Docker's official GPG key
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc


13.4 Set permissions
sudo chmod a+r /etc/apt/keyrings/docker.asc


These steps tell Ubuntu to trust packages signed by Docker's official signing key.
Step 14 — Add the Docker package repository
Now run the following command exactly. It configures Ubuntu to get Docker packages from Docker's official repository.
sudo tee /etc/apt/sources.list.d/docker.sources <<EOF
Types: deb
URIs: https://download.docker.com/linux/ubuntu
Suites: $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}")
Components: stable
Architectures: $(dpkg --print-architecture)
Signed-By: /etc/apt/keyrings/docker.asc
EOF


This creates a file:
/etc/apt/sources.list.d/docker.sources


What is a repository?
Think of it like an app store for Linux.

Ubuntu's default repository contains Ubuntu packages. This adds Docker's official package store, so we can install the supported Docker Engine.

Now refresh the package list:
sudo apt update


If successful, you should see package information from:
download.docker.com


The commands above follow Docker's official Ubuntu installation instructions. 
Docker Docs

Checkpoint
Run Step 14 and confirm that sudo apt update completes without errors.