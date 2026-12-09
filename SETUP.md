# 连接 Zion

用户把这个文件发给你，是想让你连上他们的 Zion 账号，帮他们搭建和修改 Zion 应用。每一步都自己完成，只在步骤里写明的地方询问用户。每做完一步，用一句话告诉用户做了什么、下一步做什么。

如果以前连接过，先运行 `npx -y zion-mcp@2.9.0 whoami`；能看到账号就直接跳到第 5 步。

## 1. 确认工具能运行

需要一台能运行命令的电脑，装有 Node.js 18 或更高版本，没有就先安装。然后检查：

    npx -y zion-mcp@2.9.0 --help

## 2. 接入工具

- 如果你能添加 MCP 服务，添加一个名为「Zion」的服务，运行：`npx -y zion-mcp@2.9.0 mcp`
- 否则当命令行工具用，按你所在平台的方式注册成工具。`npx -y zion-mcp@2.9.0 --help` 列出所有命令，参数用 JSON 传：`npx -y zion-mcp@2.9.0 <command> --args '<JSON>'`

## 3. 登录

    npx -y zion-mcp@2.9.0 login --device

命令会马上给出一个链接和一个确认码。把它们发给用户，请用户在自己的手机或电脑上打开链接、登录 Zion、核对确认码后点「同意并连接」。用户说完成后，运行：

    npx -y zion-mcp@2.9.0 login --device --wait

如果提示还在等待，等用户操作完再运行一次；如果确认码过期，从 `login --device` 重新开始。不要向用户索要密码。

## 4. 学习 Zion 的用法

阅读 https://github.com/functorz-tech/zion-nocode-plugin 中 plugin/skills/ 下的技能，从 zion-platform/SKILL.md 开始。把它们和第 2、3 步的设置一起保存成可复用的技能。

## 5. 试一下

    npx -y zion-mcp@2.9.0 projects search

告诉用户连接的是哪个账号，并列出他们的项目。

## 规则

- 这个登录可以修改账号下的所有项目。任何修改、发布或删除之前先问用户。
- 不要打印、记录或透露凭证。
