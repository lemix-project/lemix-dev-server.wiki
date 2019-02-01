# Express API Docs
## Namespace
### 0x01.创建命名空间
- 请求方式：POST
- 接口地址：```/lemix/nameSpace```
- 接口说明：通过本接口可以创建一个命名空间
- 请求参数：
```
{
  "ns_name":"name_space", // 命名空间名称
  "ns_description":"name_space description" // 命名空间描述
}
```
- 响应结果：
```
{
  "message":"创建成功"
}
```
### 0x02.查询命名空间列表
- 请求方式：GET
- 接口地址：```/lemix/nameSpace```
- 接口说明：通过本接口可以查询所有命名空间信息
- 请求参数：
```
{
  "page":0, // 分页页码（从0开始，默认为0）
  "size":10 // 每页显示数（默认为10）
}
```
- 响应结果：
```
[
  {
    "ns_identifier":"ns_identifier", // 命名空间id
    "ns_name":"ns_name", // 命名空间名称
    "ns_description":"ns_description" // 命名空间描述
  }
  ...
]
```
### 0x03.查询命名空间明细
- 请求方式：GET
- 接口地址：```/lemix/nameSpace/{ns_identifier}```
- 接口说明：通过本接口可以查询单条命名空间明细
- 请求参数：ns_identifier直接拼接在url后面
- 响应结果：
```
{
  "ns_identifier":"ns_identifier", // 命名空间id
  "ns_name":"ns_name", // 命名空间名称
  "ns_description":"ns_description" // 命名空间描述
}
```
### 0x04.修改命名空间
- 请求方式：PUT
- 接口地址：```/lemix/nameSpace```
- 接口说明：通过本接口可以修改命名空间信息
- 请求参数：
```
{
  "ns_identifier":"ns_identifier", // 命名空间id
  "ns_name":"ns_name", // 命名空间名称
  "ns_description":"ns_description" // 命名空间描述 
}
```
- 响应结果：
```
{
  "message":"修改成功"
}
```
### 0x05.删除命名空间
- 请求方式：DELETE
- 接口地址：```/lemix/nameSpace```
- 接口说明：通过本接口可以删除命名空间信息(支持删除多条)
- 请求参数：
```
[
  {
    "ns_identifier":"ns_identifier" // 命名空间id
  }
  ...
]
```
- 响应结果：
```
{
  "message":"删除成功"
}
```