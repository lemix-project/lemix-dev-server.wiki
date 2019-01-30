# Express API Docs
## Namespace
### 0x01.创建命名空间
- 请求方式：POST
- 接口地址：/lemix/nameSpace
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
// success
{
  "message":"创建成功"
}
// fail
{
  "code":"" // 错误码
  "message":"" // 错误信息
}
```