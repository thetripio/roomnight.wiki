# 合约地址
* Ropsten：[0x6A9C0fDAa9361b44eeE09ad0d0304ec941173361](https://ropsten.etherscan.io/address/0x6A9C0fDAa9361b44eeE09ad0d0304ec941173361)
* Main：[0xe79c61B12279D65413Ff6C670D5d7aaC689158f6](https://ropsten.etherscan.io/address/0xe79c61B12279D65413Ff6C670D5d7aaC689158f6)

# 查询
## 库存查询
| inventoriesOfDate  |                          |
|:----------------------------|:-------------------------|
| Description                 | 通过商户Id、RP Id和日期查询库存数量 |
| Modifier                    | 商户和RP为有效商户和RP|
| Constant                    | TRUE |

| 输入字段   | 类型     | 描述                              |
|:----------|:--------|:----------------------------------|
| _vendorId | uint256 | 商户Id                             |
| _rpid     | uint256 | RP Id                             |
| _dates    | uint256[]| 日期列表 DEMO: [20180610,20180611] |


| 输出字段  | 类型      | 描述    |
|:--------|:----------|:--------|
| 1       | uint16[]  | 库存列表 | 

## 批量查价
| pricesOfDate  |                          |
|:----------------------------|:-------------------------|
| Description                 | 通过商户Id、RP Id、日期列表、货币类型Id，查询价格列表 |
| Modifier                    | 1、商户为有效商户 2、RP为有效RP |
| Constant                    | TRUE |

| 输入字段   | 类型     | 描述                              |
|:----------|:--------|:----------------------------------|
| _vendorId | uint256 | 商户Id |
| _rpid     | uint256 | RP Id |
| _dates    | uint32[]| 日期列表 DEMO: [20180610,20180611] |
| _token    | uint256 | 货币类型Id |


| 输出字段  | 类型      | 描述    |
|:--------|:----------|:--------|
| 1       | uint256[] | 价格列表 | 

## 查价
| priceOfDate  |                          |
|:----------------------------|:-------------------------|
| Description                 | 通过商户Id、RP Id、日期、货币Id查询RP价格和库存 |
| Modifier                    | 1、商户为有效商户 2、RP为有效RP |
| Constant                    | TRUE |

| 输入字段   | 类型     | 描述                              |
|:----------|:--------|:----------------------------------|
| _vendorId | uint256 | 商户Id |
| _rpid     | uint256 | RP Id |
| _date     | uint256| 日期 DEMO: 20180630 |
| _token    | uint256 | 货币类型Id |


| 输出字段  | 类型      | 描述    |
|:--------|:----------|:--------|
| 0      | uint16 | 库存 | 
| 1       | uint256 | 价格 | 

## 批量查RP
| ratePlansOfVendor  |                          |
|:----------------------------|:-------------------------|
| Description                 | 查询指定商户下的所有RP Ids|
| Modifier                    | NULL |
| Constant                    | TRUE |

| 输入字段   | 类型     | 描述                              |
|:----------|:--------|:----------------------------------|
| _vendorId | uint256 | 商户Id |
| _from     | uint256 | 搜索开始Id |
| _limit    | uint256 | 每页搜索数量 |

| 输出字段  | 类型      | 描述    |
|:--------|:----------|:--------|
| 0      | uint256[] | RP Ids | 
| 1      | uint256 | 如果=0则搜索结束，!=0则为下一个搜索Id | 

## RP查询

| ratePlanOfVendor  |                          |
|:----------------------------|:-------------------------|
| Description                 | 获取指定商户指定RP的详细信息 |
| Modifier                    | NULL |
| Constant                    | TRUE |

| 输入字段   | 类型     | 描述                              |
|:----------|:--------|:----------------------------------|
| _vendorId | uint256 | 商户Id |
| _rpid     | uint256 | RP Id |


| 输出字段  | 类型      | 描述    |
|:--------|:----------|:--------|
| 0      | string | RP 助记名 | 
| 1      | timestamp | 创建时间戳： 精确到秒 | 
| 2      | bytes32 | IPFS的地址 | 

## 批量查询价格和库存
| pricesAndInventoriesOfDate  |                          |
|:----------------------------|:-------------------------|
| Description                 | 通过商户Id、RP Id、日期列表、货币类型Id，查询价格列表 |
| Modifier                    | 1、商户为有效商户 2、RP为有效RP |
| Constant                    | TRUE |

| 输入字段   | 类型     | 描述  |
|:----------|:--------|:------|
| _vendorId | uint256 | 商户Id |
| _rpid     | uint256 | RP Id |
| _dates    | uint256[] | 日期列表 DEMO: [20180610,20180611] |
| _token    | uint256 | 货币类型Id |

| 输出字段  | 类型      | 描述    |
|:--------|:----------|:--------|
| 0      | uint256[] | 价格列表 | 
| 1      | uint16[] | 库存列表 | 

# 更新
## 批量更新价格
| updatePrices  |                          |
|:----------------------------|:-------------------------|
| Description                 | 更新指定RP的价格和库存 |
| Modifier                    | 1、调用者为RP持有人 2、被修改RP为有效RP |
| Constant                    | FALSE |

| 输入字段   | 类型     | 描述  |
|:----------|:--------|:------|
| _rpid | uint256 | RP Id |
| _dates    | uint256[] | 日期列表 DEMO: [20180610,20180611] |
| _inventory | uint16 |库存数量 |
| _tokens    | uint256[] | 调整的货币类型Ids |
| _prices    | uint256[] | 调整的货币对应的价格 |

| 事件  |       |
|:--------|:----------|
| RatePlanPriceChanged    | (uint256 indexed _rpid) | 

## 批量更新库存
| updateInventories  |                          |
|:----------------------------|:-------------------------|
| Description                 | 更新指定RP的库存数量 |
| Modifier                    | 1、调用者为RP持有人 2、被修改RP为有效RP |
| Constant                    | FALSE |

| 输入字段   | 类型     | 描述  |
|:----------|:--------|:------|
| _rpid | uint256 | RP Id |
| _dates    | uint256[] | 日期列表 DEMO: [20180610,20180611] |
| _inventory | uint16 |库存数量 |


| 事件  |       |
|:--------|:----------|
| RatePlanInventoryChanged  | (uint256 indexed _rpid) | 


## 更新基础价格
| updateBasePrice  |                          |
|:----------------------------|:-------------------------|
| Description                 | 更新所有日期的基础价格，如果没有设置具体日期的价格，也可以通过基础价格售卖 |
| Modifier                    | 1、调用者为RP持有人 2、被修改RP为有效RP |
| Constant                    | FALSE |

| 输入字段   | 类型     | 描述  |
|:----------|:--------|:------|
| _rpid | uint256 | RP Id |
| _tokens    | uint256[] | 调整的货币类型Ids |
| _prices | uint256[] |调整的货币对应的价格 |
| _inventory | uint16 |库存数量 |


| 事件  |       |
|:--------|:----------|
| RatePlanBasePriceChanged  | (uint256 indexed _rpid) | 

## 创建RP
| createRatePlan  |                          |
|:----------------------------|:-------------------------|
| Description                 | 生成新的RP |
| Modifier                    | 调用者为有效商户 |
| Constant                    | FALSE |

| 输入字段   | 类型     | 描述  |
|:----------|:--------|:------|
| _name | string | RP 助记名 |
| _ipfs    | bytes32 | RP 在IPFS上的存储地址 |

| 事件  |       |
|:--------|:----------|
| RatePlanCreated  | (address indexed _vendor, string _name, bytes32 indexed _ipfs) | 


## 删除RP
| removeRatePlan  |                          |
|:----------------------------|:-------------------------|
| Description                 | 删除指定RP信息 |
| Modifier                    | 限定RP持有人调用 |
| Constant                    | FALSE |

| 输入字段   | 类型     | 描述  |
|:----------|:--------|:------|
| _rpid | uint256 | RP Id |

| 事件  |       |
|:--------|:----------|
| RatePlanRemoved  | (address indexed _vendor, uint256 indexed _rpid) | 

## 修改RP
| modifyRatePlan  |                          |
|:----------------------------|:-------------------------|
| Description                 | 需改指定RP信息 |
| Modifier                    | 限定RP持有人调用 |
| Constant                    | FALSE |

| 输入字段   | 类型     | 描述  |
|:----------|:--------|:------|
| _rpid | uint256 | RP Id |
| _name | string | RP 助记名 |
| _ipfs | bytes32 | RP 信息在IPFS上的存放地址 |

| 事件  |       |
|:--------|:----------|
| RatePlanModified  | (address indexed _vendor, uint256 indexed _rpid, string name, bytes32 _ipfs) | 