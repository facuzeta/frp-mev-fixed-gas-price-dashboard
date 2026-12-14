# MEV in fixed gas price blockchains: dashboard

A web dashboard that tracks cyclic arbitrage MEV on **Terra Classic** and **Osmosis**, two Cosmos chains with a fixed gas price. Built during the Flashbots MEV research fellowship ([FRP-21](https://github.com/flashbots/mev-research/blob/main/FRPs/completed/FRP-21.md)), as a companion to the paper [MEV in fixed gas price blockchains: Terra Classic as a case of study](https://arxiv.org/abs/2303.04242). Talk: [FRP 21: MEV in Fixed Gas Price Blockchains](https://www.youtube.com/watch?v=QCKbSYG7fz0).

## How it works

- **Django + PostgreSQL**, run with Docker Compose.
- **Terra Classic:** loads historical blocks, transactions and detected arbitrages from public dumps (a small subset of about 350 MB, or the full set of about 7.5 GB).
- **Osmosis:** a cron job pulls new blocks every hour from an RPC provider. A Go decoder built on the Osmosis codebase decodes the transactions, and the app finds the arbitrages in them.
- **Pages:** arbitrage activity for a date range, and views by transaction, block, pool, token, contract and sender address.

Related: [frp-mev-fixed-gas-price-analysis](https://github.com/facuzeta/frp-mev-fixed-gas-price-analysis), the notebooks behind the paper.

## How to run

1. Define a new file ./dashboard_site/dashboard_site/.env  with a new secrete key for Django, and the api key of allthatnode.com.

For example:


```
DEBUG=on
OSMOSIS_DECODER_BIN_FN='/code/osmosisd_decoder'
OSMOSIS_LCD_URL='https://osmosis-mainnet-rpc.allthatnode.com:1317'
OSMOSIS_RPC_URL='https://osmosis-mainnet-rpc.allthatnode.com:26657'
SECRET_KEY='<your-django-secret-key>'
ALLTHATNODE_APIKEY='<your-allthatnode-api-key>'
```

2. Build and run container: docker-compose up  --build

3. Populate data: follow the instructions in [populate_data.md](populate_data.md)

4. Check http://localhost:8000/ 

5. Start cron-job to get osmosis data from allthatnode.com:

```bash
docker-compose exec web service cron start
```

## TODO:

1. Add apache or nginx for production environment (right now is running with runserver)
