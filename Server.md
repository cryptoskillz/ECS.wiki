# Introduction

The server components have been designed as a REST api that handles all the interaction between Bitcoin Core and the there parts of the code base namely CDN, WWW & ADMIN.

## Installation

Download [Bitcoin Core](https://bitcoin.org/en/bitcoin-core/)

Run it using the following command from a terminal client

`./Bitcoin-Qt -server -rpcuser=test  -rpcpassword=test -rest  -prune -deprecatedrpc=signrawtransaction`

Browse to the server directory in another terminal window and type the following:

`node app.js`




