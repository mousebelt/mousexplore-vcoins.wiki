This will come after done https://github.com/gedanziger/nrlxplore-backend/wiki/Neo

# Neo node apis
API for accessing data from the NRLXplorer. All data is provided through GET requests in /api/v1.

# Summary
## Functions

**get_address(hash)**

_Returns the address model from its_ `hash_string`

**get_address_abstracts(hash, page)**

_Returns abstract models for an address from its_ `hash_string`, paginated

**get_address_neon(hash)**

_Returns the address model from its_ `hash_string`

**get_address_to_address_abstracts(hash1, hash2, page)**

_Returns abstract models for an address, to an address from their_ `hash_string`, paginated

**get_all_nodes()**

_Returns all working nodes and their respective heights. Information is updated each minute_

**get_asset(hash)**

_Returns asset model from its_ `hash_string`

**get_assets()**

_Returns registered assets in the chain_

**get_balance(hash)**

_Returns the balance for an address from its_ `hash_string`

**get_block(hash_or_integer)**

_Returns the block model from its_ `hash_string` or `height`

**get_claimable(hash)**

_Returns the AVAILABLE claimable transactions for an address, from its_ `hash_string`

**get_claimed(hash)**

_Returns the claimed transactions for an address, from its_ `hash_string`

**get_fees_in_range(height_string)**

_Returns the the total of spent fees in the network between a height range_

**get_height()**

_Returns the blockchain current height, as determined by the majority of working nodes_

**get_highest_block()**

_Returns the highest block model in the chain_

**get_last_blocks()**

_Returns the last 20 block models_

**get_last_transactions(type)**

_Returns the last 20 transaction models in the chain for the selected_ `type`. _If no_ `type` _is provided, returns all types_

**get_last_transactions_by_address(hash_string, page)**

_Returns the last 15 transaction models in the chain for the selected address from its_ `hash_string`, paginated

**get_nodes()**

_Returns nodes with the majority of block heigh value_

**get_transaction(hash)**

_Returns the transaction model through its_ `hash_string`

**get_unclaimed(hash)**

_Returns the unclaimed gas for an address from its_ `hash_string`


# Functions

**get_address(hash)**

_Returns the address model from its_ `hash_string`

```
/get_address/{hash_string}
{
  "txids": [
    {
      "txid": "tx_id_string",
      "balance": "balance_object_snapshot"
    },
    ...
  ],
  "claimed": [
    {
      "txids": [
        "tx_id_string",
        "tx_id_string",
        "tx_id_string",
        ...
      ],
      "asset": "name_string",
      "amount": "float",
    },
    ...
  ],
  "balance": [
    {
      "asset": "name_string",
      "amount": float,
      "unspent": [
        {
          "txid": "tx_id_string",
          "value": float,
          "n": integer
        },
        ..
      ]
    }
    ...
  ],
  "address": "hash_string"
}
```

**get_address_abstracts(hash, page)**

_Returns abstract models for an address from its_ `hash_string`, paginated

```
/get_address_abstracts/{hash_string}/{page}
[
  {
    "address_from": "hash_string",
    "address_to": "hash_string",
    "amount": string,
    "block_height": integer,
    "txid": "tx_id_string",
    "asset": "asset_id_string",
    "time": integer,
  },
  ...
]
```

**get_address_neon(hash)**

_Returns the address model from its_ `hash_string`

```
/get_address_neon/{hash_string}
{
  "txids": [
    {
      "txid": "tx_id_string",
      "balance": "balance_object_snapshot"
    },
    ...
  ],
  "claimed": [
    {
      "txids": [
        "tx_id_string",
        "tx_id_string",
        "tx_id_string",
        ...
      ],
      "asset": "name_string",
      "amount": "float",
    },
    ...
  ],
  "balance": [
    {
      "asset": "name_string",
      "amount": float,
      "unspent": [
        {
          "txid": "tx_id_string",
          "value": float,
          "n": integer
        },
        ..
      ]
    }
    ...
  ],
  "address": "hash_string"
}
```

**get_address_to_address_abstracts(hash1, hash2, page)**

_Returns abstract models for an address, to an address from their_ `hash_string`, paginated

```
/get_address_to_address_abstracts/{hash_string}/{hash_string}/{page}
[
  {
    "address_from": "hash_string",
    "address_to": "hash_string",
    "amount": string,
    "block_height": integer,
    "txid": "tx_id_string",
    "asset": "asset_id_string",
    "time": integer,
  },
  ...
]
```

**get_all_nodes()**

_Returns all working nodes and their respective heights. Information is updated each minute_

```
/get_all_nodes
[
  {
    "url": "http://localhost:8080",
    "height": 1239778
  },
  ...
]
```

**get_asset(hash)**

_Returns asset model from its_ `hash_string`

```
/get_asset/{hash_string}
{
  "type": "type_string",
  "txid": "tx_id_string",
  "precision": integer,
  "owner": "hash_string",
  "name": [
    {
      "name": "name_string",
      "lang": "language_code_string"
    },
    ...
  ],
  "issued": float,
  "amount": float,
  "admin": "hash_string"
}
```

**get_assets()**

_Returns registered assets in the chain_

```
/get_assets
[
  {
    "type": "type_string",
    "txid": "tx_id_string",
    "precision": integer,
    "owner": "hash_string",
    "name": [
      {
        "name": "name_string",
        "lang": "language_code_string"
      },
      ...
    ],
    "issued": float,
    "amount": float,
    "admin": "hash_string"
  },
  ...
]
```

**get_balance(hash)**

_Returns the balance for an address from its_ `hash_string`

```
/get_balance/{hash_string}
{
  "balance": [
    {
      "asset": "name_string",
      "amount": float,
      "unspent": [
        {
          "txid": "tx_id_string",
          "value": float,
          "n": integer
        },
        ...
      ]
    }
    ...
  ],
  "address": "hash_string"
}
```

**get_block(hash_or_integer)**

_Returns the block model from its_ `hash_string` or `height`

```
/get_block/{hash_string}
/get_block/{height}
{
  "version": integer,
  "tx_count": integer,
  "transactions": [
    "tx_id_string",
    ...
  ],
  "time": unix_time,
  "size": integer,
  "script": {
    "verification": "hash_string",
    "invocation": "hash_string"
  },
  "previousblockhash": "hash_string",
  "nonce": "hash_string",
  "nextconsensus": "hash_string",
  "nextblockhash": "hash_string",
  "merkleroot": "hash_string",
  "index": integer,
  "hash": "hash_string",
  "confirmations": integer
}
```

**get_claimable(hash)**

_Returns the AVAILABLE claimable transactions for an address, from its_ `hash_string`

```
/get_claimable/{hash_string}
{
  "unclaimed": float,
  "claimable": [
    {
      "txid": "tx_id_string",
      "n": integer,
      "value": float,
      "unclaimed": float,
      "start_height": integer,
      "end_height": integer
    },
    ...
  ],
  "address": "hash_string"
}
```

**get_claimed(hash)**

_Returns the claimed transactions for an address, from its_ `hash_string`

```
/get_claimed/{hash_string}
{
  "claimed": [
    {
      "txids": [
        "tx_id_string",
        "tx_id_string",
        "tx_id_string",
        ...
      ],
      "asset": "name_string",
      "amount": "float",
    },
    ...
  ],
  "address": "hash_string"
}
```

**get_fees_in_range(height_string)**

_Returns the the total of spent fees in the network between a height range_

```
/get_fees_in_range/500-1000
{
  "total_sys_fee": 0,
  "total_net_fee": 0
}
```

**get_height()**

_Returns the blockchain current height, as determined by the majority of working nodes_

```
/get_height
{
  "height": 1239809
}
```

**get_highest_block()**

_Returns the highest block model in the chain_

```
/get_highest_block
{
  "version": integer,
  "tx_count": integer,
  "transactions": [
    "tx_id_string",
    ...
  ],
  "time": unix_time,
  "size": integer,
  "script": {
    "verification": "hash_string",
    "invocation": "hash_string"
  },
  "previousblockhash": "hash_string",
  "nonce": "hash_string",
  "nextconsensus": "hash_string",
  "nextblockhash": "hash_string",
  "merkleroot": "hash_string",
  "index": integer,
  "hash": "hash_string",
  "confirmations": integer
}
```

**get_last_blocks()**

_Returns the last 20 block models_

```
/get_last_blocks
[
  {
    "version": integer,
    "tx_count": integer,
    "transactions": [
      "tx_id_string",
      ...
    ],
    "time": unix_time,
    "size": integer,
    "script": {
      "verification": "hash_string",
      "invocation": "hash_string"
    },
    "previousblockhash": "hash_string",
    "nonce": "hash_string",
    "nextconsensus": "hash_string",
    "nextblockhash": "hash_string",
    "merkleroot": "hash_string",
    "index": integer,
    "hash": "hash_string",
    "confirmations": integer
  },
  ...
]
```

**get_last_transactions(type)**

_Returns the last 20 transaction models in the chain for the selected_ `type`. _If no_ `type` _is provided, returns all types_

```
/get_last_transactions/{type}
/get_last_transactions
[{
    "vouts": [
      {
        "value": float,
        "n": integer,
        "asset": "name_string",
        "address": "hash_string"
      },
      ...
    ],
    "vin": [
      {
        "value": float,
        "txid": "tx_id_string",
        "n": integer,
        "asset": "name_string",
        "address_hash": "hash_string"
      },
      ...
    ],
    "version": integer,
    "type": "type_string",
    "txid": "tx_id_string",
    "time": unix_time,
    "sys_fee": "string",
    "size": integer,
    "scripts": [
      {
        "verification": "hash_string",
        "invocation": "hash_string"
      }
    ],
    "pubkey": hash_string,
    "nonce": integer,
    "net_fee": "string",
    "description": string,
    "contract": array,
    "claims": array,
    "block_height": integer,
    "block_hash": "hash_string",
    "attributes": array,
    "asset": array
  },
  ...
]
```

**get_last_transactions_by_address(hash_string, page)**

_Returns the last 15 transaction models in the chain for the selected address from its_ `hash_string`, paginated

```
/get_last_transactions_by_address/{hash_string}/{page}
[{
    "vouts": [
      {
        "value": float,
        "n": integer,
        "asset": "name_string",
        "address": "hash_string"
      },
      ...
    ],
    "vin": [
      {
        "value": float,
        "txid": "tx_id_string",
        "n": integer,
        "asset": "name_string",
        "address_hash": "hash_string"
      },
      ...
    ],
    "transfers": [
      {
        "address_from": "hash_string",
        "address_to": "hash_string",
        "amount": "integer",
        "block_height": "integer",
        "txid": "tx_id_string",
        "contract": "token_contract_string",
        "time": "integer",
      },
      ...
    ],
    "version": integer,
    "type": "type_string",
    "txid": "tx_id_string",
    "time": unix_time,
    "sys_fee": "string",
    "size": integer,
    "scripts": [
      {
        "verification": "hash_string",
        "invocation": "hash_string"
      }
    ],
    "pubkey": hash_string,
    "nonce": integer,
    "net_fee": "string",
    "description": string,
    "contract": array,
    "claims": array,
    "block_height": integer,
    "block_hash": "hash_string",
    "attributes": array,
    "asset": array
  },
  ...
]
```

**get_nodes()**

_Returns nodes with the majority of block heigh value_

```
/get_nodes
{
  "urls": [
    "http://127.0.0.1: 8080",
    ....
  ]
}
```

**get_transaction(hash)**

_Returns the transaction model through its_ `hash_string`

```
/get_transaction/{hash_string}
{
  "vouts": [
    {
      "value": float,
      "n": integer,
      "asset": "name_string",
      "address": "hash_string"
    },
    ...
  ],
  "vin": [
    {
      "value": float,
      "txid": "tx_id_string",
      "n": integer,
      "asset": "name_string",
      "address_hash": "hash_string"
    },
    ...
  ],
  "version": integer,
  "type": "type_string",
  "txid": "tx_id_string",
  "time": unix_time,
  "sys_fee": "string",
  "size": integer,
  "scripts": [
    {
      "verification": "hash_string",
      "invocation": "hash_string"
    }
  ],
  "pubkey": hash_string,
  "nonce": integer,
  "net_fee": "string",
  "description": string,
  "contract": array,
  "claims": array,
  "block_height": integer,
  "block_hash": "hash_string",
  "attributes": array,
  "asset": array
}
```

**get_unclaimed(hash)**

_Returns the unclaimed gas for an address from its_ `hash_string`

```
/get_unclaimed/{hash_string}
{
  "unclaimed": float,
  "address": "hash_string"
}
```