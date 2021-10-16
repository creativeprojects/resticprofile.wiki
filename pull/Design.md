# Pull model design

## Introduction

The idea is to allow a resticprofile instance (the server) sending a request to a client to backup some data to some location

## Pre-requisite

The client
- should have SSH installed, with the SFTP subsystem available
- doesn't need to have anything else installed (no resticprofile, no rsync)
- doesn't even need to have any configuration profile, or repository keys installed either

## Configuration

The resticprofile server will need this configuration for each SSH connection (client):
- IP address
- SSH port
- Username
- SSH Private key (**no password authentication**)
- name of the profile and commands to run

Optional:
- Client SSH signature
- Working directory

## Model

The server
1. initiates a SSH connection with a client
2. checks if resticprofile binary is available (and which version)
3. sends the resticprofile binary (if needed) using SFTP
4. sends the configuration profile along with the repository key (also via SFTP)
5. runs the resticprofile profile command(s)
6. closes the SSH connection when it's finished

The output logs can be sent through the SSH output pipe back to the instance who initiated the connection (server), or they can be stored locally and copied back to the server using SFTP once finished (to be confirmed)
