## Requirements

### Recommended specs

- x86_64 or arm64 architecture CPU (AES extensions recommended) 
- 4GB RAM Minimum (8GB recommended)
- 250GB SSD or NVMe disk (less with pruning enabled)

### OS
To proceed you need a fresh server with Linux. The supported distributions are Debian, Ubuntu and Fedora, although it can probably run on any other distribution that has all the requirements pre-installed (curl, git, docker & docker-compose).

:warning: This project is **not** supposed to run on desktop or laptop computers, unless they are dedicated to run a node or for testing purposes. :warning:

## Installation

To install all dependencies and docker images to start, just run the command in the website [xmr.sh](https://xmr.sh/).

The wizard will ask few simple questions, just the minimum to start the services with sane settings. 

* **TLS/SSL** It is recommended to have a server with a DNS domain associated to it and a public IP, so the Let's Encrypt certificates can be created  to expose the different services using a trusted TLS/SSL connection. If you don't have a domain, just leave the option empty and it will create self signed certificates. Not ideal, but the node can still be used by most wallets and services.

* **Pruning** Don't enable blockchain pruning unless your disk space is very limited, this way your node can help the network sharing all the Monero blocks!

* **CORS headers** Web applications that want to use the daemon or services may need the Access-Control-Allow-Origin header to work. Enabling this will allow all domains with a wildcard (*). You can adjust to your own whitelist of domains later after the installation is complete.

* **Tor** Enabling this option will automatically create an onion hidden service for the Monero daemon, and the address will be shown at the end.

* **LWS** To use your node with light wallets like MyMonero, you need to enable this option and also configure your service with some post installation steps. Check the [LWS]() section in the wiki.

* **Grafana** To give more insight on your node, a Grafana + Prometheus service can be enabled. Log in to the dashboard with the `admin` user and the password provided to see the dashboard. Here's a screenshot of how it looks like (there are many more metrics!):
![Screenshot_2022-06-09_10-45-34](https://user-images.githubusercontent.com/170204/172818197-327cd474-dc0e-4069-bcba-cfcf0e776a60.png)
 
* **Watchtower** By default, xmr.sh will download the latest monero stable image available, pointing to the `latest` tag. If you enable this option, the watchtower service will download and run a new version shortly after it's published. Disable if you want to update manually or control the version to run.