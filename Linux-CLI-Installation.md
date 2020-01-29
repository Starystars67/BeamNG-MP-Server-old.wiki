# How To Install NodeJS Server On Linux Server (Using Command Line / Terminal)
## Check Internet Speed
`curl -s https://raw.githubusercontent.com/sivel/speedtest-cli/master/speedtest.py | python3 -`

## Install NodeJS
`curl -sL https://deb.nodesource.com/setup_10.x | sudo -E bash -`

`sudo apt install nodejs`

## Download the Server Code
`git clone https://github.com/Starystars67/BeamNG-MP-Server-old.git`

Then Move to it

`cd BeamNG-MP-Server/`

## Install Dependencies
`npm i`

## Start Server
`node index`

# How To Install Rust Server On Linux Server (Using Command Line / Terminal)
## Check Internet Speed
`curl -s https://raw.githubusercontent.com/sivel/speedtest-cli/master/speedtest.py | python3 -`

## Install Rust
`curl https://sh.rustup.rs/ -sSf | sh`

`source $HOME/.cargo/env`

``

## Download the Server Code
`git clone https://github.com/Starystars67/BeamNG-MP-Server.git`
Then Move to it
`cd BeamNG-MP-Server/`
`git checkout Rust`
`cd ..`
`cd BeamNG-MP-Server/`

## Install Dependancies for C language
`sudo apt install build-essential`

## Start Server
`cargo run`