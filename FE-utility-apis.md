These apis will be used in Frontend.

## get block list
```
Get block list in height desecending order by offset, count.
Working on btc, eth, neo, ltc nodes.
```
- method: GET
- url: /blocks 
- params

Name | Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
offset | Number | No | 0 | offset from latest block
count | Number | No | 10 | block count


* returns

>https://github.com/gedanziger/nrlxplore-vcoins/wiki/Bitcoin#get-latest-blocks-from-offset-and-count  
>https://github.com/gedanziger/nrlxplore-vcoins/wiki/Ethereum#get-latest-blocks  
>https://github.com/gedanziger/nrlxplore-vcoins/wiki/NEO#getBlocks  
>https://github.com/gedanziger/nrlxplore-vcoins/wiki/Stellar#get-latest-ledgers  

_for successed case_
```
{ status: 200, msg: 'success', data: [block] }
```

_for failed case_
```
{ status: 400, msg: 'error string', data: error }
```

## get transaction list
```
Get transaction list by offset, count, order.
```
- method: GET
- url: /transactions 
- params

Name | Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
offset | Number | No | 0 | offset
count | Number | No | 10 | block count
order | Boolean | No | 0 | 0 => newest first order, 1 => time ascending order


* returns

>https://github.com/gedanziger/nrlxplore-vcoins/wiki/Bitcoin#get-bitcoin-transaction-by-offset-count-order

_for successed case_
```
{ status: 200, msg: 'success', data: [transaction] }
```

_for failed case_
```
{ status: 400, msg: 'error string', data: error }
```
