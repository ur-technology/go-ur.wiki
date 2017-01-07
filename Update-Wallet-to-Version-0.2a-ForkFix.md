To get the new Wallet up and running it is needed to clean Chaindata and Nodes-Cache first.

Here is a short instruction how to do it on linux.


----


1.Download the latest GUR Wallet from 

[Link](https://github.com/ur-technology/go-ur/releases)

2.Move old blockchain-data

````mv ~/.ur/chaindata ~/.ur/chaindata.old $$ mv ~/.ur/gur/chaindata ~/.ur/gur/chaindata.old````

3.Delete Nodes-Cache

````rm -fr ~/.ur/nodes && rm -fr ~/.ur/gur/nodes````

4.Start UR-Wallet with Option --fast

It would take some time to sync the correct Blockchain, the initial Boot-Nodes are hardcoded into the Wallet-Source.

_(The commands are in the code-boxes, you are able to copy and past them into your Linux-Terminal.)_