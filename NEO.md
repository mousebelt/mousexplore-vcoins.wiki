# Neo
These are Neo apis.  
api prefix: '/api/v1'  


- Get latest block list
```
/**
 * Get latest block list
 * POST /blocks/latest
 * 
 * @param {Number} count 
 * 
 * @return
 * { "status": 200, "msg": "success", "data": [blocks] }
 * 
 * block: {
            "hash": "0x4708829b458f53921839d87b721e4e42ef9d27f2083a87cb38f523cf556224ca",
            "size": 686,
            "version": 0,
            "previousblockhash": "0xf064a5f865cc2eb2d77cc4214d1483cd0f25555b2a95d965f54331a070db3983",
            "merkleroot": "0x0ba2f72cabb58bd0e7bdcd4a8cdfd58c6f4e75792cde1bb5285a611213dff96a",
            "time": 1478009068,
            "index": 69588,
            "nonce": "b12ce7f04858d3f7",
            "nextconsensus": "APyEx5f4Zm4oCHwFWiSTaph1fPBxZacYVR",
            "script": {
                "invocation": "400326428e56374f1f2e9cf436afd8968124c750f5e3d0c56365e25963f0d9773303780fab49276183d30cee6de8d3004bc58b6556d29cbfca4160d5fe7df315854014d86bc1f2862f1542a66ef7d04a33b6001936a5f906b94c3d4f3b3a4df732d689e48c9404fe46c7220e51ec72ab7ddfe4897caa985052b4112c422c855500f940c62be8e64cf3019f7448f0924cd69cfce527aa0b50fdd7c5daed34074208034041fbf8a96c9a9ae048dd34a8f3930b96127ba2904494a876e548bdfe9af0304d4054d3bbbdb3f3e3889cd97c7d5a4b34f0fdd09669228f51fbe142c8c1e58564f853e42623d46dc347f3ab92a83ad9880a014b45ee2ac6ee9627932723f9f81b254048af07cfc3ee4579682d5e8caa178b690c11180280d5695965470e2d1046cc29e783aad3b6d960fa8e33f80079ae039a2ed6853a887f746e05bb6068cfdd47c1",
                "verification": "552102486fd15702c4490a26703112a5cc1d0923fd697a33406bd5a1c00e0013b09a7021024c7b7fb6c310fccf1ba33b082519d82964ea93868d676662d4a59ad548df0e7d2102aaec38470f6aad0042c6e877cfd8087d2676b0f516fddd362801b9bd3936399e2103b209fd4f53a7170ea4444e0cb0a6bb6a53c2bd016926989cf85f9b0fba17a70c2103b8d9d5771d8f513aa0869b9cc8d50986403b78c6da36890638c3d46a5adce04a2102ca0e27697b9c248f6f16e085fd0061e26f44da85b58ee835c110caa5ec3ba5542102df48f60e8f3e01c48ff40b9b7f1310d7a8b2a193188befe1c2e3df740e89509357ae"
            },
            "tx": [
                {
                    "txid": "0x0ba2f72cabb58bd0e7bdcd4a8cdfd58c6f4e75792cde1bb5285a611213dff96a",
                    "size": 10,
                    "type": "MinerTransaction",
                    "version": 0,
                    "attributes": [],
                    "vin": [],
                    "vout": [],
                    "sys_fee": "0",
                    "net_fee": "0",
                    "scripts": [],
                    "nonce": 1213780983
                }
            ],
            "confirmations": 1,
            "nextblockhash": "0x4530743a9a497b77c24249e995b832e7216e6a0283ca6a4a0b7bfb19c54c4566"
        }
 */
```

- Get block list
```
/**
 * POST /blocks 
 * Get block list
 * 
 * @param {Number} index: 69588
 * @param {Number} count: 20
 * 
 * @return
 * { "status": 200, "msg": "success", "data": [blocks] }
 * 
 * block: {
            "hash": "0x4708829b458f53921839d87b721e4e42ef9d27f2083a87cb38f523cf556224ca",
            "size": 686,
            "version": 0,
            "previousblockhash": "0xf064a5f865cc2eb2d77cc4214d1483cd0f25555b2a95d965f54331a070db3983",
            "merkleroot": "0x0ba2f72cabb58bd0e7bdcd4a8cdfd58c6f4e75792cde1bb5285a611213dff96a",
            "time": 1478009068,
            "index": 69588,
            "nonce": "b12ce7f04858d3f7",
            "nextconsensus": "APyEx5f4Zm4oCHwFWiSTaph1fPBxZacYVR",
            "script": {
                "invocation": "400326428e56374f1f2e9cf436afd8968124c750f5e3d0c56365e25963f0d9773303780fab49276183d30cee6de8d3004bc58b6556d29cbfca4160d5fe7df315854014d86bc1f2862f1542a66ef7d04a33b6001936a5f906b94c3d4f3b3a4df732d689e48c9404fe46c7220e51ec72ab7ddfe4897caa985052b4112c422c855500f940c62be8e64cf3019f7448f0924cd69cfce527aa0b50fdd7c5daed34074208034041fbf8a96c9a9ae048dd34a8f3930b96127ba2904494a876e548bdfe9af0304d4054d3bbbdb3f3e3889cd97c7d5a4b34f0fdd09669228f51fbe142c8c1e58564f853e42623d46dc347f3ab92a83ad9880a014b45ee2ac6ee9627932723f9f81b254048af07cfc3ee4579682d5e8caa178b690c11180280d5695965470e2d1046cc29e783aad3b6d960fa8e33f80079ae039a2ed6853a887f746e05bb6068cfdd47c1",
                "verification": "552102486fd15702c4490a26703112a5cc1d0923fd697a33406bd5a1c00e0013b09a7021024c7b7fb6c310fccf1ba33b082519d82964ea93868d676662d4a59ad548df0e7d2102aaec38470f6aad0042c6e877cfd8087d2676b0f516fddd362801b9bd3936399e2103b209fd4f53a7170ea4444e0cb0a6bb6a53c2bd016926989cf85f9b0fba17a70c2103b8d9d5771d8f513aa0869b9cc8d50986403b78c6da36890638c3d46a5adce04a2102ca0e27697b9c248f6f16e085fd0061e26f44da85b58ee835c110caa5ec3ba5542102df48f60e8f3e01c48ff40b9b7f1310d7a8b2a193188befe1c2e3df740e89509357ae"
            },
            "tx": [
                {
                    "txid": "0x0ba2f72cabb58bd0e7bdcd4a8cdfd58c6f4e75792cde1bb5285a611213dff96a",
                    "size": 10,
                    "type": "MinerTransaction",
                    "version": 0,
                    "attributes": [],
                    "vin": [],
                    "vout": [],
                    "sys_fee": "0",
                    "net_fee": "0",
                    "scripts": [],
                    "nonce": 1213780983
                }
            ],
            "confirmations": 1,
            "nextblockhash": "0x4530743a9a497b77c24249e995b832e7216e6a0283ca6a4a0b7bfb19c54c4566"
        }
 */
```

- Get block info from hash or index
```
/**
 * POST /block
 * Get block info from hash or index
 * 
 * @param {String|Int} height: "0x4708829b458f53921839d87b721e4e42ef9d27f2083a87cb38f523cf556224ca" | 69588
 *                              if height is String, it is hash
 *                              if height is Number, it is index
 * 
 * @return
 * { "status": 200, "msg": "success", "data": block }
 * 
 * block: {
            "hash": "0x4708829b458f53921839d87b721e4e42ef9d27f2083a87cb38f523cf556224ca",
            "size": 686,
            "version": 0,
            "previousblockhash": "0xf064a5f865cc2eb2d77cc4214d1483cd0f25555b2a95d965f54331a070db3983",
            "merkleroot": "0x0ba2f72cabb58bd0e7bdcd4a8cdfd58c6f4e75792cde1bb5285a611213dff96a",
            "time": 1478009068,
            "index": 69588,
            "nonce": "b12ce7f04858d3f7",
            "nextconsensus": "APyEx5f4Zm4oCHwFWiSTaph1fPBxZacYVR",
            "script": {
                "invocation": "400326428e56374f1f2e9cf436afd8968124c750f5e3d0c56365e25963f0d9773303780fab49276183d30cee6de8d3004bc58b6556d29cbfca4160d5fe7df315854014d86bc1f2862f1542a66ef7d04a33b6001936a5f906b94c3d4f3b3a4df732d689e48c9404fe46c7220e51ec72ab7ddfe4897caa985052b4112c422c855500f940c62be8e64cf3019f7448f0924cd69cfce527aa0b50fdd7c5daed34074208034041fbf8a96c9a9ae048dd34a8f3930b96127ba2904494a876e548bdfe9af0304d4054d3bbbdb3f3e3889cd97c7d5a4b34f0fdd09669228f51fbe142c8c1e58564f853e42623d46dc347f3ab92a83ad9880a014b45ee2ac6ee9627932723f9f81b254048af07cfc3ee4579682d5e8caa178b690c11180280d5695965470e2d1046cc29e783aad3b6d960fa8e33f80079ae039a2ed6853a887f746e05bb6068cfdd47c1",
                "verification": "552102486fd15702c4490a26703112a5cc1d0923fd697a33406bd5a1c00e0013b09a7021024c7b7fb6c310fccf1ba33b082519d82964ea93868d676662d4a59ad548df0e7d2102aaec38470f6aad0042c6e877cfd8087d2676b0f516fddd362801b9bd3936399e2103b209fd4f53a7170ea4444e0cb0a6bb6a53c2bd016926989cf85f9b0fba17a70c2103b8d9d5771d8f513aa0869b9cc8d50986403b78c6da36890638c3d46a5adce04a2102ca0e27697b9c248f6f16e085fd0061e26f44da85b58ee835c110caa5ec3ba5542102df48f60e8f3e01c48ff40b9b7f1310d7a8b2a193188befe1c2e3df740e89509357ae"
            },
            "tx": [
                {
                    "txid": "0x0ba2f72cabb58bd0e7bdcd4a8cdfd58c6f4e75792cde1bb5285a611213dff96a",
                    "size": 10,
                    "type": "MinerTransaction",
                    "version": 0,
                    "attributes": [],
                    "vin": [],
                    "vout": [],
                    "sys_fee": "0",
                    "net_fee": "0",
                    "scripts": [],
                    "nonce": 1213780983
                }
            ],
            "confirmations": 1,
            "nextblockhash": "0x4530743a9a497b77c24249e995b832e7216e6a0283ca6a4a0b7bfb19c54c4566"
        }
 */
```

- Get txs from block
```
/**
 * POST /block/txs
 * Get txs from block
 * 
 * @param {String|Int} height: "0x5a6ef8a1b8a4c040145c5fbc0ade618edab81f31ab97618801ad8beee3217fc0" | 3333
 *                              if height is String, it is hash
 *                              if height is Number, it is index
 * 
 * @return
 * { "status": "200", "msg": "success", "data": [txs] }
 * 
 * tx: {
        "txid": "0x0ba2f72cabb58bd0e7bdcd4a8cdfd58c6f4e75792cde1bb5285a611213dff96a",
        "size": 10,
        "type": "MinerTransaction",
        "version": 0,
        "attributes": [],
        "vin": [],
        "vout": [],
        "sys_fee": "0",
        "net_fee": "0",
        "scripts": [],
        "nonce": 1213780983
    }
 */
```