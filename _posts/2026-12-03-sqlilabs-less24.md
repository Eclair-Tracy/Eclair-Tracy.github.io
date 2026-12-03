---
title: Sqli-labs Less-24 Writeup
date: 2026-12-03
categories: 渗透测试
tags: [Sqli-labs, SQL注入, Web, 二次注入]
---

## 一、 漏洞概述
- **关卡**：Less-24
- **漏洞类型**：二次注入（Second-Order SQL Injection）
- **注入点**：修改密码功能中的 `username` 参数
- **闭合方式**：单引号 `'` 配合注释符 `#`
- **核心原理**：恶意数据在“存入”时被转义，但在后续“取出并使用”时，未经过滤直接拼接进新的 SQL 语句中。

## 二、 渗透测试过程

### 1. 分析业务逻辑
访问 Less-24 关卡，页面包含**注册（New User）**、**登录（Login）**和**修改密码（Forgot Your Password）** 三个功能。
后端数据库存在一个默认的 `admin` 用户。

尝试在注册、登录处直接使用 `admin' #` 等 Payload，发现都被严格转义（`addslashes`），无法直接注入。但漏洞往往隐藏在数据流转的过程中。

### 2. 植入恶意数据（存入阶段）
点击 `New User` 进入注册页面，构造一个特殊的用户名：
- **Username**：`admin'#` （注意这里不要带空格，`#` 是注释符）
- **Password**：`123456`

点击注册。虽然在注册时 `#` 和 `'` 被转义成了 `admin\'#` 存入了数据库，但这在数据库里就是真实的字符串 `admin'#`。

### 3. 登录并触发注入（取出阶段）
1. 使用刚刚注册的账号（`admin'#` / `123456`）进行登录。
2. 登录成功后，点击 `Forgot Your Password` 进入重置密码页面。
3. 在重置页面输入：
   - **Username**: `admin'#`
   - **New Password**: `hacked123`
4. 点击重置。

### 4. 漏洞触发原理分析
重置密码时，后端的 SQL 语句大概是这样的：
```sql
UPDATE users SET password='$new_pass' WHERE username='$username';
```

当后端从 Session 或表单中取出刚才存储的 admin'# 进行拼接时，语句变成了：

```sql
UPDATE users SET password='hacked123' WHERE username='admin'#';
```

奇迹发生了：# 截断了后面的 '，导致整个 WHERE 条件变成了 username='admin'。因此，我们不仅修改了自己账号的密码，还成功修改了系统默认管理员 admin 的密码为 hacked123！

### 5. 验证利用结果

点击 Logout 退出当前账号。
使用系统默认管理员账号登录：

· Username: admin
· Password: hacked123
  成功登录 admin 账号，越权操作完成！

## 三、 通关 Payload 汇总

步骤 操作位置 Payload 说明
1. 注册 注册页面 admin'# 植入被转义但会存入 DB 的恶意用户名
2. 登录 登录页面 admin'# / 123456 正常登录该恶意账号
3. 触发 重置密码页 用户名填 admin'#，新密码填 hacked123 触发 UPDATE 注入
4. 验证 登录页面 admin / hacked123 验证是否成功篡改了管理员密码
