We need to review and add apis.
This page defines apis : @method, @url, @params, @returns

## get block list
```
Get block list in height desecending order by offset, count
```
- method: GET
- url: /blocks 
- params

Name | Type | Mandatory | Default | Description
------------ | ------------ | ------------ | ------------ | ------------
offset | Number | NO | 0 | offset from latest block
count | Number | NO | 25 | block count


* returns

_for successed case_
```
{ status: 200, msg: 'success', data: [block] }

block = {
    height,
    hash,
    timestamp
}
```

_for failed case_
```
{ status: 400, msg: 'error string', data: error }
```

