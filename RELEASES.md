# Release notes

One entry per published chain version, newest first: the chain, the shekyl-core commit it was forged at, the artifact's digest, what the chain is for, and what moved it if it replaced an earlier version.

## chain-l at shekyl-core `b36c851df9`

- **Digest:** `sha256:7446f21ec6a330d59773befa4c3898874c2d42956cb8bbb9646a02d0fa35aee3`, published by the publish workflow's run 53037063069 (2027-01-01), forged at `b36c851df94444aa2519af60b65b8f02d9ee3ba4` (shekyl-core #2155, `CF-R32`), pinned there. Before the publish, a build host forged the same commit. Its `blocks.txt`, corpus, trace and manifest matched the runner's byte for byte, and its `blocks.txt` matched the one committed at that commit: that is the determinism check.
- **Manifest:** [`chains/chain-l/b36c851df94444aa2519af60b65b8f02d9ee3ba4/manifest.json`](chains/chain-l/b36c851df94444aa2519af60b65b8f02d9ee3ba4/manifest.json) (SHA-256 `4723bd1e…6749e5`, the pinned layer).
- **For:** Chain L, the lifecycle chain, grown: 9,000 blocks on the main chain (tip 8,999) with six alternative branches, 9,223 corpus records and 942 transactions. Corpus `d395d13c…002a04` (38,191,396 bytes), trace `58a37923…c9c073` (1,528,492 bytes). The runner forged it in 3,145 s.
- **Moved by:** `CF-R32`'s growth of Chain L. The reorg cap rises from 10 to 128, and `reorg-at-cap` switches 128 deep. The fork's 74 blocks are 2,040 through 2,113, on main block 2,039; they are offered when the main tip is 2,114, and the branch is held across the 2,048 seed point (`fork-held-past-seed-point`). The chain ends in a wave of 52 complete trees demoted by one deadline pass (`slash-wave-eve` at 8,699, `slash-wave` at 8,999). The first moved ledger line is 327: the earlier version (shekyl-core `2e82511ac7`) has height 309 on `alt:3`, this one height 319 on `main`. Events before it keep their heights; the three named here are new, and the other 33 keep their names.

## chain-l at shekyl-core `49c85b7c7d`

- **Digest:** `sha256:bd192067b4b383241f7495bd226a20421fe3eaeac20f4ac896fa03da1fd50b4b`, published by the publish workflow's run 50697345729 (2026-12-20), forged at `49c85b7c7d81b10eda5501cb4958930872f5e4d1` (shekyl-core #1908), pinned there. A second run, 50746160452 (2026-12-21), forged the same commit again and gave the same digest.
- **Manifest:** [`chains/chain-l/49c85b7c7d81b10eda5501cb4958930872f5e4d1/manifest.json`](chains/chain-l/49c85b7c7d81b10eda5501cb4958930872f5e4d1/manifest.json) (SHA-256 `8522b40b…a04748`, the pinned layer).
- **For:** Chain L, the lifecycle chain, as below: 5,182 blocks on the main chain (tip 5,181) with five alternative branches, 5,213 corpus records and 838 transactions. Corpus `db42d6ef…cc1904` (20,121,752 bytes), trace `bc2754df…02c83b` (536,077 bytes).
- **Moved by:** the fixed persona transaction shapes and the 100 SKL complete-tree bond (`SL-D13`, `ABS-D1`), under which the earlier version is refused at height 901. The first moved block is height 101; blocks 0 to 100 are the earlier version's. The event `first-exit-drain` replaces `first-collect`: a released persona's two coins return to the principal in one drain. The other 32 events keep their names.

## chain-m at shekyl-core `bb8967f8ff`

- **Digest:** `sha256:39b1a27510c7e38f40d525ecfce2cb6d40f7676735e74c00bd68c87bd29ec846`, published by the publish workflow's run 48408475653 (2026-12-10), forged at `bb8967f8ff6f780586ce22c296b384a3d52d5700` (shekyl-core #1645, `CF-7`), pinned there.
- **Manifest:** [`chains/chain-m/bb8967f8ff6f780586ce22c296b384a3d52d5700/manifest.json`](chains/chain-m/bb8967f8ff6f780586ce22c296b384a3d52d5700/manifest.json) (SHA-256 `7999c832…773d16`, the pinned layer).
- **For:** Chain M, the max-bundle chain, at regtest's identity and difficulty 1 on 200-block epochs (reorg cap 10): 1,125 blocks on the main chain (tip 1,124), 1,129 ledger lines and 15,280 transactions, with four controls on branches of their own. The measured blocks are the costliest spend shape filled to the design-load weight limit beside a bundle section of 584 draws. Corpus `8e59f327…fcd897de` (514,671,626 bytes), trace `a19eca63…ea00f83c` (2,152,229 bytes).
- **Replaced:** no earlier published version; a new chain.

## chain-l at shekyl-core `a0a14fe33c`

- **Digest:** `sha256:e495eb26f10886bc47648f4e96f3efe1804daef049639786acbd70d0c09d3755`, forged at `a0a14fe33c870be431c85d708e758dc038cad99f` and published twice from that commit, by runs 46121635148 and, after the package was deleted, 46184393336 (2026-11-28): one digest both times. The chain and its pin are in shekyl-core #1566 (`CF-4b`).
- **Manifest:** [`chains/chain-l/a0a14fe33c870be431c85d708e758dc038cad99f/manifest.json`](chains/chain-l/a0a14fe33c870be431c85d708e758dc038cad99f/manifest.json) (SHA-256 `224d2db4…605c`, the pinned layer).
- **For:** Chain L, the lifecycle chain, at regtest's identity and difficulty 1 on the settled schedule (settlement epoch 300 blocks, reorg cap 10): 5,179 blocks on the main chain (tip 5,178) with five alternative branches, 5,210 corpus records and 836 transactions. It carries every event the forge's catalogue can place on a chain today, from the first spends, the filled blocks and the reorgs through two shard closes, a compact and a complete-tree join, a settled epoch, an emission claim, a slash, a reinstate, a release and the collect. Tests and benches start from snapshots of the store a production replay of it leaves at named events. Every forged transaction pays the standard rung of the fee ladder the daemon serves for its block and passed the daemon's pool before its block was mined. Corpus `9838bf0d…63d4e` (20,072,525 bytes), trace `eb2b0094…d2058d` (535,786 bytes).
- **Replaced:** no earlier published version; a new chain.

## shard-fill at shekyl-core `30042dfc9a`

- **Digest:** `sha256:6f756839f47b11e0e5fa2c0eab717c94c6f8a7a2fce0faec87a804fd63255629`, published by the publish workflow's run 45071747638 (2026-11-22), forged at `30042dfc9a37926f721a38c7a96805aa3372a1b5` (shekyl-core #1524, `CF-R29`), pinned there.
- **Manifest:** [`chains/shard-fill/30042dfc9a37926f721a38c7a96805aa3372a1b5/manifest.json`](chains/shard-fill/30042dfc9a37926f721a38c7a96805aa3372a1b5/manifest.json) (SHA-256 `a11f91d4…aac39`, the pinned layer).
- **For:** three shards closed by real spends, at regtest's identity and difficulty 1: the chain the ingest's scenario fills and the chain store's prune and slash tests build on.
- **Moved by:** forged fees (`CF-R29`). Every forged transaction pays the standard rung of the fee ladder the daemon serves for its block, the tier a wallet pays by default, and passed the daemon's pool before its block was mined, so a daemon loads the chain through its own acceptance. The first moved block is height 928, the first spend; blocks 0 to 927 are the earlier version's. The block count, the transaction count and the shards' close heights (945, 962, 979) are unchanged. The corpus (`56744607…`), the trace (`9036692e…`) and the manifest moved.

## shard-fill at shekyl-core `6bef7f0fbd`

- **Digest:** `sha256:8e9fb90d9099dbf159e1447bf2b3daa4d35c32e884e3c1cbf3ec129b4241e175`, published by the publish workflow's run 44932808209 (2026-11-21), forged at `6bef7f0fbdcaa82d6fa0169b82430b042389119c` (shekyl-core #1500, `CF-4b`), pinned there.
- **Manifest:** [`chains/shard-fill/6bef7f0fbdcaa82d6fa0169b82430b042389119c/manifest.json`](chains/shard-fill/6bef7f0fbdcaa82d6fa0169b82430b042389119c/manifest.json) (SHA-256 `93c5a9ad…7ed2`, the pinned layer).
- **For:** three shards closed by real spends, at regtest's identity and difficulty 1: the chain the ingest's scenario fills and the chain store's prune and slash tests build on.
- **Moved by:** trace version 2 (`CF-4b`). The trace carries the store's tables digest at each of the chain's three indexed events, under `application/vnd.shekyl.trace.v2`. The blocks are the earlier version's (`blocks.txt` byte-identical) and so is the corpus (`e9320e38…`); only the trace and the manifest moved.

## shard-fill at shekyl-core `7e1f143424`

- **Digest:** `sha256:568aca6c0776228da682b71d5766262208180ad18b0a9b24a0f2e82f9b01a300`, published by the publish workflow's run 44857446184 (2026-11-21), forged at `7e1f143424e17151de3c48ea6b682c812ffa4324` (shekyl-core #1491, `CF-3`), pinned there.
- **Manifest:** [`chains/shard-fill/7e1f143424e17151de3c48ea6b682c812ffa4324/manifest.json`](chains/shard-fill/7e1f143424e17151de3c48ea6b682c812ffa4324/manifest.json) (SHA-256 `6b94820a…b888ab`, the pinned layer).
- **For:** three shards closed by real spends, at regtest's identity and difficulty 1: the chain the ingest's scenario fills and the chain store's prune and slash tests build on.
- **Moved by:** corpus layout 5 (`CF-3`). The corpus is written at the new layout, under `application/vnd.shekyl.corpus.v5`, the layers named by that commit's `forge --layers`. The blocks are the earlier version's (`blocks.txt` byte-identical) and so is the trace (`5879def7…`); only the corpus and the manifest moved.

## shard-fill at shekyl-core `8ecd609385`

- **Digest:** `sha256:1cd48e4d42bb99fffcf7cfba79385c19a9157025bc04c2f60ff7c0687f0c1296`, forged at `8ecd6093859c424ef7d1858dc894eed345009260` and published twice from that commit, by runs 44452616267 and, after the package was deleted, 44533937333 (2026-11-19): one digest both times. The chain landed in shekyl-core #1432 and its pin in #1464 (`CF-4a`).
- **Manifest:** [`chains/shard-fill/8ecd6093859c424ef7d1858dc894eed345009260/manifest.json`](chains/shard-fill/8ecd6093859c424ef7d1858dc894eed345009260/manifest.json) (SHA-256 `82aee296…bf80`, the pinned layer).
- **For:** as above, at corpus layout 4.
- **Replaced:** no earlier published version. It replaced the captured `shard-fill.bin` checked into shekyl-core, whose bytes did not regenerate.
