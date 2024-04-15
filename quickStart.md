Gokins一款由Go语言和Vue编写的款轻量级、能够持续集成和持续交付的工具.

持续集成和持续交付 作为一个可扩展的自动化服务器，Gokins 可以用作简单的 CI 服务器，或者变成任何项目的持续交付中心
简易安装 Gokins 是一个基于 Go 的独立程序，可以立即运行，包含 Windows、Mac OS X 和其他类 Unix 操作系统。
安全 绝不收集任何用户、服务器信息，是一个独立安全的服务
**Gokins 官网**
地址 : http://gokins.cn

可在官网上获取最新的Gokins动态

**Gokins Demo**
http://demo.gokins.cn
```
用户名: guest
密码: 123456
```
**Quick Start**
It is super easy to get started with your first project.

### Step 1: 环境准备
Mysql5.7 +
Docker(非必要)

### Step 2: 下载(64位)
Linux下载:http://down.gokins.cn/static/golang/gokins/gokins

Mac下载:http://down.gokins.cn/static/golang/gokins/gokins_mac

Windows下载:http://down.gokins.cn/static/golang/gokins/gokins.exe

Docker下载: docker pull mgr9525/gokins:latest

我们推荐使用docker或者直接下载release的方式安装Gokins`

### Step 3: 启动服务
# shell
./gokins

# docker
`docker run -d mgr9525/gokins:latest`
Step 3: 安装Gokins
访问 http://localhost:8030进入到Gokins安装页面

![anzhuang](https://github.com/gokins-x/gokins/assets/26450489/1e57a50c-b37e-486b-915f-9436c9735418)

按页面上的提示填入信息

默认管理员账号密码

username :gokins

pwd: 123456

### Step 4: 新建流水线
进入到流水线页面
点击新建流水线
![xinjian](https://github.com/gokins-x/gokins/assets/26450489/85174dd5-4df4-49df-b530-9ff761111801)

填入流水线基本信息

流水线配置
```yml
version: 1.0
vars:
stages:
  - stage:
    displayName: build
    name: build
    steps:
      - step: shell@sh
        displayName: test-build
        name: build
        env:
        commands:
          - echo Hello World
```

关于流水线配置的YML更多信息请访问 YML文档

运行流水线
![yunxing](https://github.com/gokins-x/gokins/assets/26450489/7951aca4-ecd5-4fb3-85ab-cfe74e2be100)

这里可以选择输入仓库分支或者commitSha,如果不填则为默认分支

查看运行结果

![jieguo](https://github.com/gokins-x/gokins/assets/26450489/bf31517e-9d00-4cba-be8f-f9f2ca7fe3d1)








































































