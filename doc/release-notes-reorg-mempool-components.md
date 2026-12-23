Mempool
-------

- When a block on a BLSCT chain is disconnected, the transactions it confirmed
  now go back to the mempool one by one. Before, the node put back the single
  combined transaction the block held, and if the mempool refused it, every
  transaction in it was dropped, along with the unconfirmed transactions that
  spent their outputs. This happened when one transaction in the block spent
  another's output, when the combined transaction was over the standard size
  limit, and when the new chain had confirmed only some of them.
- The node knows what a block's combined transaction was built from when those
  transactions were still held in its mempool as the block arrived, and only for
  recent blocks. It forgets on restart. When it did not know every transaction,
  it puts the combined transaction back as before, and if the mempool refuses
  that, returns the transactions it did know.

Wallet
------

- A wallet that keeps full transactions (`storage_output=false`) replaces its
  sends and receives with the block's combined transaction once it confirms.
  After a reorg, once one of the transactions it was built from returns to the
  mempool, the wallet puts its own records back as they were, with their
  comments and fees.
- A wallet whose only record is the combined transaction, such as one restored
  from its seed, keeps it until the transactions that returned account for
  everything of the wallet's in it, and lists it with what they leave out.
- `listsinceblock` does not list a combined transaction the wallet has dropped
  this way under `removed`, and `gettransaction` no longer finds it, although
  `-walletnotify` announced it.
