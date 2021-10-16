# Pull model overview

## Introduction

The idea is to allow a resticprofile instance (the server) sending a request to a client to backup some data to some location

## Assumptions and Dependencies

The client
- should have SSH installed, with the SFTP subsystem available
- should have private key authentication configured (no password authentication)
- doesn't need to have anything else installed (no restic, no resticprofile, no rsync)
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
- TCP port to forward (in case the client doesn't have direct access to the repository). It could be dynamically generated
- Option to leave the configuration profile and repository key on the client machine (which allow restoring files without the need of the server) *Default is to leave or to delete?*
- Option to send logs to the standard output (back to the server) or store them locally and send them at the end (SFTP)

## Model

The server
1. initiates a SSH connection with a client
2. checks if restic and resticprofile binaries are available (and which version)
3. sends the restic and/or resticprofile binaries (if needed) using SFTP
4. sends the configuration profile along with the repository key (also via SFTP)
5. runs the resticprofile profile command(s)
6. deletes the configuration profile and repository key (but leaves the binaries behind)
7. closes the SSH connection when it's finished

The output logs can be sent through the SSH output pipe back to the instance who initiated the connection (server), or they can be stored locally and copied back to the server using SFTP once finished (to be confirmed)
