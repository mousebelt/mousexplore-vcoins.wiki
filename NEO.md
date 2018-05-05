# Neo node apis
All api prefix is /api/v1.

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

_Returns the last 20 transaction models in the chain for the selected type. If no type is provided, returns all types_

**get_last_transactions_by_address(hash_string, page)**

_Returns the last 15 transaction models in the chain for the selected address from its_ `hash_string`, paginated

**get_nodes()**

_Returns nodes with the majority of block heigh value_

**get_transaction(hash)**

_Returns the transaction model through its_ `hash_string`

**get_unclaimed(hash)**

_Returns the unclaimed gas for an address from its_ `hash_string`

