# ClassMates 是一个使用 Node + React 开发的 Web 应用

## 数据库结构

### user 表

```javascript
{
    _id: ID, // 主键,
    name: String, // 用户名,
    gender: Enum, // 性别
    address: String, // 城市
    contact: String, // 联系方式
    avatar: AvatarId // 头像
}
```

### 附件表

```javascript
{
    _id: ID, // 主键,
    file: String, // 文件地址,
    mime: String, // mime 类型
}
```
