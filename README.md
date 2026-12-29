# ARQOP Scrypt proxy pool

This deployment runs a second instance of the published ARQOP Stratum proxy image for Scrypt miners. It keeps the existing SHA256D proxy and its schedule unchanged.

## Route schedule

The proxy uses per-worker weighted round robin with equal weights and 60-second slots:

| Route | Miningcore endpoint | Work |
| --- | --- | --- |
| Litecoin | `miningcore:8892` | Litecoin, plus merged Mydogecoin and Worldcoin rewards |
| Zetacoin | `miningcore:8890` | Direct Scrypt |
| Doriancoin | `miningcore:8893` | Direct Scrypt |

Each connected worker gets one minute on each route per three-minute cycle. Switching routes reconnects the miner, so the configured slot duration reduces the fraction of time spent reconnecting compared with shorter slots.

## Miner connection

The public TCP 4445 path is live and passed a Stratum subscribe check. Connect with:

```text
stratum+tcp://pool.arqop.org:4445
```

The endpoint speaks plain Stratum over TCP. The proxy forwards the miner's password to Miningcore. Use the miner username for its normal worker identity and include route payout selectors in the password when desired:

```text
ltc=<LTC-address>;mydoge=<MYDOGE-address>;wdc=<WDC-address>;zet=<ZET-address>;dor=<DOR-address>
```

The Litecoin route passes `mydoge` and `wdc` through to Miningcore for its merged child pools. Missing selectors fall back to the relevant Miningcore pool wallet.

## Deployment

The Compose service binds host TCP 4445 to the proxy's container listener on TCP 3333. It joins the existing `arqop-pool_pool` Docker network to reach Miningcore. Its config is mounted read-only, its state volume is unique, and its proxy admin API and Getwork listener are disabled.

Run from this directory on Elias:

```sh
docker compose up -d
```

Check startup and upstream status with:

```sh
docker compose ps
docker compose logs --tail=100 proxy
```

The Compose service binds host TCP 4445 to the proxy's container listener on TCP 3333. The edge path to `pool.arqop.org:4445` was reachable during the 2026-12-28 ET deployment check.
