## What?

The page outlines the different sections of the project's documentation, along with some additional information at the bottom.

## FAQ

**Read the [FAQ](wiki/FAQ) first** if you encounter a problem.

## Install

- [Linux](wiki/Install-(Linux))
- [Mac](wiki/Install-(Mac))
- [Windows](wiki/Install-(Windows))

## Usage

- [Linux](wiki/Usage-(Linux))
- [Mac](wiki/Usage-(Mac))
- [Windows](wiki/Usage-(Windows))

## Services

The project is made up of the following services:

- [neo-local-faucet](https://github.com/CityOfZion/neo-local-faucet) (dev faucet)
- [neo-local-privatenet](https://hub.docker.com/r/cityofzion/neo-local-privatenet/) (consensus nodes)
- [neo-python](https://github.com/CityOfZion/neo-python) (development CLI)
- [neo-scan](https://github.com/CityOfZion/neo-scan) (block explorer)
- [postgres](https://hub.docker.com/_/postgres/) (database for neo-scan)
- [autoheal](https://github.com/willfarrell/docker-autoheal) (Service Health Management)

## Block Explorer

View what is happening on your local blockchain: [http://localhost:4000](http://localhost:4000)

## Configuration

- [Customising the Faucet](wiki/Customising-the-Faucet)
- [Mounting Wallet Files](wiki/Mounting-Wallet-Files)

## Troubleshooting

If you have an issue then please contact any of the 
[contributors](https://github.com/CityOfZion/neo-local/graphs/contributors) on the 
[Slack City of Zion](https://cityofzion.slack.com/), or create an [issue](https://github.com/CityOfZion/neo-local/issues/new).

The **Makefile** is designed to simplify the setup process, however in doing so it can 
obscure debugging. Thus it is recommended to run the Docker commands manually if you encounter 
an error, as outlined in [Usage (Windows)](wiki/Usage-(Windows)).