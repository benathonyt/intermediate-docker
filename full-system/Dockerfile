FROM ubuntu
RUN apt update

RUN apt install -y build-essential make cmake nano vim sudo

RUN apt install -y iproute2 ssh xauth x11-apps
RUN apt install -y galculator

# Setup User
RUN useradd --create-home -s /bin/bash benathon
RUN echo "%benathon ALL=(ALL) NOPASSWD:ALL" >> /etc/sudoers

USER benathon
WORKDIR /home/benathon

# ssh for user
RUN mkdir -m 700 -p /home/benathon/.ssh && \
touch /home/benathon/.ssh/authorized_keys && \
chmod -R 600 /home/benathon/.ssh/*
