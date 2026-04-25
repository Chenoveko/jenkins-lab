# Start from the official Jenkins base image
FROM jenkins/jenkins:lts-jdk21

# Switch to root user to install packages
USER root

# Update and upgrade packages
RUN apt update && apt upgrade -y

# Install required packages
RUN apt install -y pipx lsb-release

# Install Ansible via pipx
RUN pipx install --include-deps ansible

# Add pipx binaries to PATH
ENV PATH="$PATH:/var/jenkins_home/.local/bin"

# Add Docker official GPG key
RUN curl -fsSLo /usr/share/keyrings/docker-archive-keyring.asc \
  https://download.docker.com/linux/debian/gpg

# Add Docker repository
RUN echo "deb [arch=$(dpkg --print-architecture) \
  signed-by=/usr/share/keyrings/docker-archive-keyring.asc] \
  https://download.docker.com/linux/debian \
  $(lsb_release -cs) stable" > /etc/apt/sources.list.d/docker.list

# Install Docker CLI
RUN apt update && apt install -y docker-ce-cli

# Switch back to the default Jenkins user for security
USER jenkins
