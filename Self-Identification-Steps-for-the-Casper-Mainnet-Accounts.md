**{Work in Progress}**

Casper Account Info Contract allows account owners to provide information about themselves to the public by specifying a URL to a [Casper Account Info Standard](https://github.com/make-software/casper-account-info-standard) file.

Follow the steps below to identify the details of your account on the Casper Mainnet. The commands are meant to be run on Ubuntu 20.04 LTS.

## Prepare your Casper Account Info Standard file

* [Right click here](https://casper-account-info-example.make.services/.well-known/casper/account-info.casper-test.json) and select `Save Link As...` (or the proper option for your Browser) to download the sample Casper Account Info Standard file.

* Adapt the file to match your details, and publish it at `https://YOURDOMAIN/.well-known/casper/account-info.casper.json`
  * (If your website is at https://MYSUPERDOMAIN.COM, then your account info file should be reachable at `https://MYSUPERDOMAIN.COM/.well-known/casper/account-info.casper.json`)

## Install the prerequisites

To run the commands in the instructions, you need to have a recent version of `casper-client` and `jq` installed. Run the commands below to make sure you have them on your node.

### Update package repositories

```
sudo apt update
```

### Install helpers

```
sudo apt install jq -y
```

We will use `jq` to process JSON responses from API later in the process.

### Add Casper repository

Execute the following in order to add the Casper repository to `apt` in Ubuntu.

```
echo "deb https://repo.casperlabs.io/releases" bionic main | sudo tee -a /etc/apt/sources.list.d/casper.list
curl -O https://repo.casperlabs.io/casper-repo-pubkey.asc
sudo apt-key add casper-repo-pubkey.asc
sudo apt update
```

### Install casper-client

```
sudo apt install casper-client -y
```

## Set the environment variables

Please set the following environment variables, which are reused across the instructions:

```
NODE_ADDRESS=185.198.72.171
CHAIN_NAME=casper
ACCOUNT_KEYS_PATH=/etc/casper/validator_keys
ACCOUNT_INFO_CONTRACT_HASH=fb8e0215c040691e9bbe945dd22a00989b532b9c2521582538edb95b61156698
```

The values provided above assume that you are running commands on your Mainnet validator node.