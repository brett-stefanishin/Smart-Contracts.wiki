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
$ /Applications/Ethereum\ Wallet.app /Contents/MacOS\Ethereum\ Wallet --rpc /User/%User%/Documents/private_chain_tutorial/chain/geth.ipc
```

