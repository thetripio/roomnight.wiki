# 合约地址
* Ropsten：[0x4062a6E1281eB26C56E21E3e73CB55a325397b29](https://ropsten.etherscan.io/address/0x4062a6E1281eB26C56E21E3e73CB55a325397b29)
* Main：[0x09FD12C95F8b4738609cF38D58DDaD0Abb792cd3](https://ropsten.etherscan.io/address/0x09FD12C95F8b4738609cF38D58DDaD0Abb792cd3)

# 查询
## 获取所有商户ID
| getVendorIds |                     |
|:--------------|:-------------------|
| Description  |  获取所有支持的商户Ids |
| Modifier     | NULL                |
| Constant     | TRUE                |

| 输入字段  | 类型    | 描述                         |
|:---------|:-------|:----------------------------|
| _from   | uint256 | 搜索开始Id，如果=0则从头开始搜索 |
| _limit  | uint256 | 每次搜索返回数量               |

| 输出字段  | 类型      | 描述                         |
|:--------|:---------|:----------------------------|
| 0       | uint256[] | 商户Ids                      |
| 1       | uint256   | 下一个搜索Id，如果=0标明搜索结束 |

## 通过ID获取商户详情
| getVendor |                     |
|:--------------|:-------------------|
| Description  | 获取指定商户的详细信息 |
| Modifier     | NULL                |
| Constant     | TRUE                |

| 输入字段   | 类型    | 描述   |
|:----------|:-------|:-------|
| _vendorId | uint256| 商户Id  |

| 输出字段  | 类型      | 描述                       |
|:--------|:----------|:--------------------------|
| 0       | string    | 商户名                     |
| 1       | address   | 商户地址                   |
| 2       | timestamp | 创建时间： UTC时间戳 精确到秒 |
| 3       | valid     | 商户是否有效                |

## 通过地址获取商户详情
| getVendorByAddress |                    |
|:-------------------|:-------------------|
| Description        | 获取指定商户的详细信息 |
| Modifier           | NULL               |
| Constant           | TRUE               |

| 输入字段 | 类型     | 描述        |
|:--------|:--------|:-----------|
| _vendor | address | 商户Address |

| 输出字段  | 类型      | 描述                       |
|:--------|:----------|:--------------------------|
| 0       | string    | 商户名                     |
| 1       | address   | 商户地址                   |
| 2       | timestamp | 创建时间： UTC时间戳 精确到秒 |
| 3       | valid     | 商户是否有效                |

## 获取所有支持的Token IDs
| supportedTokens |                    |
|:----------------|:-------------------|
| Description     | 获取所有支持的代币Ids |
| Modifier        | NULL               |
| Constant        | TRUE               |

| 输入字段 | 类型     | 描述                         |
|:--------|:--------|:----------------------------|
| _from   | uint256 | 搜索开始Id，如果=0则从头开始搜索 |
| _limit  | uint256 | 每次返回数量                  |

| 输出字段  | 类型      | 描述                       |
|:--------|:----------|:--------------------------|
| 0       | uint256[] | 代币Ids                    |
| 1       | address   | 下一个搜索Id，如果=0则搜索结束 |

## 通过ID获取Token详情
| getToken    |                    |
|:------------|:-------------------|
| Description | 获取指定代币的详细信息 |
| Modifier    | NULL               |
| Constant    | TRUE               |

| 输入字段  | 类型     | 描述   |
|:---------|:--------|:------|
| _tokenId | uint256 | 代币Id |

| 输出字段  | 类型   | 描述            |
|:--------|:--------|:----------------|
| 0       | string  | 代币符号         |
| 1       | string  | 代币名称         |
| 2       | uint8   | 代币支持的小数位数 |
| 3       | address | 代币地址         |


# 修改
## 跟新Token基础URI updateBaseTokenURI
| updateBaseTokenURI |                                   |
|:-------------------|:----------------------------------|
| Description        | 更新当前数字化token的URI基础地址      |
| Modifier           | msg.sender=owner(限定合约持有人执行) |
| Constant           | FALSE                             |

| 输入字段   | 类型     | 描述                      |
|:----------|:--------|:-------------------------|
| _uri      | string  | 当前数字化token的URI基础地址 |

| 事件                 |              |
|:--------------------|:-------------|
| TokenBaseURIChanged | (string _uri)|

## 添加商户 addVendor
| addVendor     |               |
|:--------------|:--------------|
| Description   | 添加商户        |
| Modifier      | 限合约持有人调用 |
| Constant      | FALSE         |

| 输入字段   | 类型     | 描述        |
|:----------|:--------|:-----------|
| _vendor   | address | 商户地址    |
| _name     | string  | 商户名      |

| 事件           |                                       |
|:--------------|:---------------------------------------|
| VendorAdded   | (address indexed _vendor, string _name)|

## 通过地址删除商户
| removeVendorByAddress |                  |
|:----------------------|:-----------------|
| Description           | 通过商户地址删除商户|
| Modifier              | 限合约持有人调用   |
| Constant              | FALSE            |

| 输入字段   | 类型     | 描述        |
|:----------|:--------|:-----------|
| _vendor   | address | 商户地址     |

| 事件           |                          |
|:--------------|:--------------------------|
| VendorRemoved | (address indexed _vendor) |

## 通过ID删除商户
| removeVendorById |                 |
|:-----------------|:----------------|
| Description      | 通过商户Id删除商户 |
| Modifier         | 限合约持有人调用   |
| Constant         | FALSE           |

| 输入字段   | 类型     | 描述        |
|:----------|:--------|:-----------|
| _vendorId | uint256 | 商户Id     |

| 事件           |                          |
|:--------------|:--------------------------|
| VendorRemoved | (address indexed _vendor) |

## 启用或者禁用商户
| makeVendorValid |               |
|:----------------|:--------------|
| Description     | 启用/禁用指定商户 |
| Modifier        | 限合约持有人调用 |
| Constant        | FALSE         |

| 输入字段   | 类型     | 描述        |
|:----------|:--------|:-----------|
| _vendorId | uint256 | 商户Id     |
| _valid    | bool    | 是否禁用    |

| 事件         |                                        |
|:------------|:---------------------------------------|
| VendorValid | (address indexed _vendor, bool _valid) |

## 添加支持的Token
| addToken    |               |
|:------------|:--------------|
| Description | 添加代币类型    |
| Modifier    | 限合约持有人调用 |
| Constant    | FALSE         |

| 输入字段   | 类型     | 描述        |
|:----------|:--------|:-----------|
| _contract | address | 代币合约地址 |

| 事件        |                          |
|:-----------|:-------------------------|
| TokenAdded | (address indexed _token) |

## 移除支持的Token
| removeToken |               |
|:------------|:--------------|
| Description | 删除代币类型    |
| Modifier    | 限合约持有人调用 |
| Constant    | FALSE         |

| 输入字段  | 类型     | 描述   |
|:---------|:--------|:------|
| _tokenId | uint256 | 代币Id |

| 事件          |                  |
|:-------------|:-----------------|
| TokenRemoved | (uint256 _index) |