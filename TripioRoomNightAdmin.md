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
## 添加商户 addVendor
## 通过地址删除商户 removeVendorByAddress
## 通过ID删除商户 removeVendorById
## 启用或者禁用商户 makeVendorValid
## 添加支持的Token addToken
## 移除支持的Token removeToken

