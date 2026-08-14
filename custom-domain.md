# 绑定自定义域名（CNAME）操作说明

> 当你拥有自己的域名后，按以下三步操作即可把站点绑定到你的域名。

## 第 1 步：配置 DNS（在域名服务商处）

二选一：

- **子域名**（如 `tip.example.com`）：添加一条 CNAME 记录
  - 主机记录：`tip`
  - 记录值：`fanhan3927.github.io`
- **根域名**（如 `example.com`）：添加 4 条 A 记录
  - 记录值：`185.199.108.153` / `185.199.109.153` / `185.199.110.153` / `185.199.111.153`

## 第 2 步：添加 CNAME 文件并推送

在仓库根目录新建一个名为 `CNAME`（无扩展名）的文件，内容只有一行你的域名（不要带 `https://`）：

```
tip.example.com
```

然后提交推送：

```bash
git add CNAME
git commit -m "add custom domain"
git push
```

## 第 3 步：等待 HTTPS 生效

GitHub Pages 会自动检测 DNS 并签发 HTTPS 证书（约几分钟到几小时）。

也可以手动确认：仓库 **Settings → Pages → Custom domain** 填入你的域名。

## 注意事项

- **DNS 生效前不要提交 CNAME 文件**，否则页面会短暂无法访问。
- 证书签发期间站点可能短暂显示"证书待签发"提示，属正常现象。
