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

The endpoint speaks plain Stratum over TCP. The Litecoin route forwards the miner's username unchanged, so use the Litecoin address and worker there as usual. The proxy forwards the password to Miningcore; put the other coin payout addresses and per-worker weights in it:

```text
username: <LTC-address>.DG07-a
password: mydoge=<MYDOGE-address>;wdc=<WDC-address>;zet=<ZET-address>;dor=<DOR-address>;weights=ltc:1/zet:1/dor:1
```

The `ltc` route key is used in `weights`; it is not a password payout selector. The Litecoin route passes `mydoge` and `wdc` through to Miningcore for its merged child pools. `zet` and `dor` select payout addresses for those direct routes; if either is omitted, the proxy uses that Miningcore pool's configured wallet.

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

The edge path to `pool.arqop.org:4445` was reachable during the 2026-12-28 ET deployment check.
