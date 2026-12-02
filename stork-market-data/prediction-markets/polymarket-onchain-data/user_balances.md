# user\_balances

Tracks each wallet's current outcome-token holdings. One record per owner / outcome-token pair, updated as balances change.

## Schema

| Column             | Description                                                             |
| ------------------ | ----------------------------------------------------------------------- |
| `id`               | Identifier for the balance record.                                      |
| `owner_address`    | Wallet that holds the outcome tokens.                                   |
| `contract_address` | ERC-1155 contract under which the balance is held.                      |
| `token_id`         | Outcome token identifier.                                               |
| `token_type`       | Token standard of the position (e.g., `ERC_1155`).                      |
| `block_number`     | Polygon block number of the most recent update to this balance.         |
| `block_timestamp`  | Timestamp of the most recent update, in Unix seconds since epoch (UTC). |
| `balance`          | Current outcome-token balance held by the owner.                        |
