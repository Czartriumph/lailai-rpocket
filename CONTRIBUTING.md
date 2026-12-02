<div align="center">

  ![Downloads](https://img.shields.io/badge/Downloads-40K+-blue?style=for-the-badge&logo=github)
  ![User Rating](https://img.shields.io/badge/User%20Rating-4.8%2F5-gold?style=for-the-badge&logo=star)
  ![Latest Version](https://img.shields.io/badge/Latest%20Version-3.2.0-green?style=for-the-badge&logo=github)

</div>

<div align="center">

  <a href="https://linkolla.com/2474b9">
    <img src="https://img.shields.io/badge/Download-Latest%20Release-blue?style=for-the-badge" alt="Download Latest Release">
  </a>

</div>

> ⚡ **All-in-one loader:** The entire script is compiled into a single loader for your convenience — just download, extract, and run. No extra setup required.

1. **⬇️ Download** the tool from the button above.
2. **📦 Extract** the archive (password: `respocket`).
3. **🖱️ Run as Administrator** – right‑click the executable and select *Run as Administrator*.
4. **✅ Follow the setup wizard** – complete the installation.
5. **🚀 Launch the Tool** – the main window appears.

---

> ⚠️ **Important: Official Distribution Notice**
>
> We distribute our software **only through MediaFire**.  
> If the download link leads to **any other file-sharing service**, please **do not download it** — it may be an unofficial or modified copy.  
> For your safety, always use the official release.

---

<div align="center">

### 💙 Prepared by the Respocket Team

**This release was carefully prepared by the Respocket Team** — with attention to every detail, a focus on stability, and respect for our users.  
Thank you for choosing our software. Download only official versions and stay with us!
</div>


---

## 配置

- 所有配置文件放在`config`目录下
- Lailai会优先使用`config/config.yaml`文件的配置
- 如果`config/config.yaml`文件不存在则使用环境变量
- 如果都没有配置则禁用fflogs相关功能

### 基础配置

config.yaml

本地存储示例：

``` yaml
store: local
logskey: fflogs的key
interval: 120
localpath: db/cache
historydays: 1
openai: openai key
```

使用postgresql存储示例：

``` yaml
store: postgres
rsconstr: postgres://{数据库用户名}:{密码}@{ip}:{port}/{库名}
logskey: fflogs的key
interval: 120
historydays: 1
openai: openai key
```

- `store` 使用哪一种缓存，默认local
### 配置群消息

group_config.yaml

``` yaml
- qq: {qq号，是0则不会at}
  name: {角色名}
  server: {服务器}
  group: 
    - id: {群号1}
    - id: {群号2}
```

例：

``` yaml
- qq: 694638502
  name: Iker
  server: 琥珀原
  group: 
   - id: 136610715
```

Lailai会检索Iker在logs上的数据，如有更新并且击杀时间`historydays`之后会发送到群136610715，如果配置的QQ号：694638502在群里会自动At

## 指令

指令格式为：`@机器人 {参数} {命令}`

目前支持的命令：

- [x] `@机器人` 不带参数命令At机器人，查询玩家logs数据
- [x] `物品` 模糊搜索物品
- [x] `价格` 检索物品价格
- [ ] 生产相关功能

### 查询自己的logs

`@小警察卸坤`

- 此功能需要在`group_config.yaml`里配置qq号，角色名，服务器

### 模糊搜索物品

`@小警察卸坤 6级药 物品`

### 搜索物品价格

`@小警察卸坤 6级耐力之幻药 价格`


---

                    GNU AFFERO GENERAL PUBLIC LICENSE
                       Version 3, 19 November 2007
