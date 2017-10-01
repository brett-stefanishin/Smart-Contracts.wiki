## Mac OSX Installation and Setup
### Introduction
Welcome to the Ethereum Private Node Setup Guide, here you will learn how to run your own private Ethereum blockchain right from your Mac!

![](https://i.imgur.com/BBIvvh9.jpg)

<i> Note that this is an OSX tutorial. Windows and Linux coming soon! </i>

### Step 1 - Install Geth and Ethereum Wallet
1. Installing Geth
Using Homebrew
```
$ brew update
$ brew upgrade
$ brew tap ethereum/ethereum
$ brew install ethereum 
```
2. Download Mist Ethereum Wallet 

Go to -> https://github.com/ethereum/mist/releases
Press<b> Download </b> and let it download. 
Save it somewhere that is easily accessible. 

### Step 2 - Initializing Your Private Chain
1. Create a new directory somewhere accessible and call it private_chain_tutorial
2. Go to and download the <b>genesis.json</b> file 
3. Using the Command Prompt, navigate into your new folder. List the files. The only file
in the directory should be the genesis.json file. 
```
$ cd Documents/private_chain_tutorial
$ ls 
genesis.json
```
Once you have successfully navigated to your new directory, you can then initialize your private chain by using the following command:
```
$ geth --datadir=./chain/ init genesis.json 
```
This will then initialize a directory for your private chain. 
### Step 3 - Open Ethereum Wallet and Begin Mining 
To open your Ethereum Wallet on a private chain, open a new console (while keeping your private chain active) and enter the following command: 
```
$ /Applications/Ethereum\ Wallet.app /Contents/MacOS\Ethereum\ Wallet --rpc /User/Brett/Documents/private_chain_tutorial/chain/geth.ipc
```
Now that your Ethereum Wallet client is open, make a new account and give it a password. Once you have created your account you can begin to mine for Ether on your private blockchain.
```
$ geth attach ipc:/Users/Brett/Documents/private_chain_tutorial/chain/geth.ipc
Welcome to the Geth JavaScript console!

instance: Geth/v1.6.7-stable-ab5646c5/darwin-amd64/go1.9
 modules: admin:1.0 debug:1.0 eth:1.0 miner:1.0 net:1.0 personal:1.0 rpc:1.0 txpool:1.0 web3:1.0

> miner.start();
null
```
If the miner is returning ```null``` it means that you have successfully set up a miner. 

### Step 4 - Completion and Stop Miner
Congrats! You can now check your Mist Ethereum Client to see that you have begun to mine Ether from your private chain. You can then use this Ether to interact with contracts in your Mist client. 
Once you would like to stop your private chain you can stop the mining process by adding the following command in your Geth console.
```
> miner.stop()
true 
```
If the console returns true it means that you have successfully stopped the miner. 

_Note that the Ether mined from your private chain is not real Ether and is used for testing and development purposes._
