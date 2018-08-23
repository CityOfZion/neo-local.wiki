## What?

This page describes how to configure the [neo-local-faucet](https://github.com/CityOfZion/neo-local-faucet) container that is within the **neo-local** stack.

## Analysing the default setup

```yaml
neo-faucet: 
  container_name: neo-faucet
  depends_on: 
    - neo-scan
  environment: 
    NEOSCAN: "neo-scan:4000"
  image: cityofzion/neo-local-faucet
  links: 
    - "neo-scan:4000"
  ports: 
    - "4002:4002"
```

The standard setup has the port opened at `4002` and is connected to the Neoscan instance over the `neo-scan:4000` address.

## Customizable parameters
Per the documentation at [the neo-local-faucet repo](https://github.com/CityOfZion/neo-local-faucet), the following parameters can be edited:
* Neoscan url
* Faucet url and port
* Admin account
* NEO and GAS rewards
* Block wait time

Use the environment variables in the docker-compose.yml to push them to the neo-local-faucet application.

**NOTE!** if the faucet isn't used locally, it is advised to edit `FAUCET_ADDRESS` to avoid CORS issues.

## Example
The following setup has changed the port, reward size and block wait time

```
neo-faucet: 
  container_name: neo-faucet
  depends_on: 
    - neo-scan
  environment: 
    NEOSCAN: "neo-scan:4000"
    PORT: "4200"
    NEO_REWARD: "1000"
    GAS_REWARD: "5000"
    MIN_BLOCK: "30000"
  image: cityofzion/neo-local-faucet
  links: 
    - "neo-scan:4000"
  ports: 
    - "4200:4200"
```

**NOTE!** if you change the `PORT`, do make sure you edit the `ports` section as well (as shown in this example)