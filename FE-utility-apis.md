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

