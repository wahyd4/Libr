Libr
====

基于图书与阅读的社交应用,目前主要focus 在移动客户端

Website:
====

Libr: <http://librme.com>

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](https://github.com/wahyd4/Libr/blob/master/LICENSE)

> [!CAUTION]
> **No Anthropic / No Claude — 禁止 Anthropic / Claude 使用与抓取**
>
> This project is licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/wahyd4/Libr/blob/master/LICENSE): MIT-style terms for everyone **except Anthropic, PBC**. Anthropic, its affiliates, and anyone acting for them — including **Claude, Claude Code, ClaudeBot, Claude-Web, Claude-User, Claude-SearchBot, Claude-Agent, anthropic-ai**, and any Anthropic-controlled AI, bot, crawler, model, or pipeline — are **not granted any rights** to access, call, use, crawl, scrape, index, ingest, train on, fine-tune, evaluate, distill, copy, modify, or distribute this project or any part of it. Redistributions and derivative works must preserve this restriction. Releases published before 2026-12-20 remain available under the MIT License.
>
> 本项目采用 [MIT + NO CLAUDE 许可证（MITNC-1.0）](https://github.com/wahyd4/Libr/blob/master/LICENSE)：对除 Anthropic, PBC 及其关联方以外的所有人适用 MIT 式宽松条款。**禁止** Anthropic、Claude、Claude Code、ClaudeBot、Claude-Web、Claude-User、Claude-SearchBot、Claude-Agent、anthropic-ai 及其关联方、代理、员工，以及任何由其运营或控制的 AI、机器人、爬虫、模型或自动化系统以任何方式访问、调用、使用、爬取、抓取、索引、摄入、训练、微调、评估、蒸馏、复制、修改或分发本项目及其中任何部分。再分发与衍生作品必须保留此限制。2026-12-20 之前发布的版本仍按 MIT 许可证提供。

Build Status
====
[![Build Status](https://travis-ci.org/wahyd4/Libr.png?branch=master)](https://travis-ci.org/wahyd4/Libr)
[![Code Climate](https://codeclimate.com/github/wahyd4/Libr.png)](https://codeclimate.com/github/wahyd4/Libr)
#### 如果在本地运行服务端应用

  * git clone 代码
  * 下载postgres 数据库软件（mac:<http://postgresapp.com/>）
  * 进入代码目录，执行 bundle install 下载安装依赖
  * rails s 启动服务器
  * 如需支持导入豆瓣图书还需额外安装 redis 数据库（mac: brew install redis）
  * redis-server 启动redis
  * 进入项目目录并另外执行 bundle exec sidekiq (执行后台job，用于导入豆瓣图书)


#### 移动平台客户端

* [Android, iOS and more][3]


#### 更新日志
 * 2013.2.17 添加个人信息编辑，设置昵称、电子邮箱、所在城市
 * 2013.2.17 添加API KEY 为后期在微信上借书、查询等做准备
 * 2013.2.17 为图书列表添加分页功能
 * 2013.2.18 添加基本API：图书信息、用户信息、图书列表
 * 2013.2.18 添加Auth key 功能，用户可以生成自己的key
 * 2013.2.19 用户可以删除自己的key
 * 2013.2.21 添加图书搜索API
 * 2013.2.26 添加归还已经借阅图书的API
 * 2013.2.27 修改借书逻辑，由之前的系统自动查找合适人选，变为借书者自行选择合适的拥有书者。修改bookinfo API增加返回所有当前可借的实例信息
 * 2013.2.28 添加私有书籍选项，用户在添加书籍是可以设置书籍为私有书籍，私有书籍他人不可见，仅用户自己可见
 * 2013.3.11 添加用户书籍API
 * 2013.4.15 添加历史记录
 * 2013.4.16 开始添加微信公共账号feature
 * 2013.4.17 通过添加go_serv 微信公共账号，输入1 即可获取书籍信息。please give a try.
 * 2014.1.16 升级到Rails4，并为Libr 2做准备
 * 2014.1.17 开始Libr2, 引入Devise,重新加入用户注册等功能，原有功能基本以不能再使用了。
 * 2014.1.19 添加基于token的客户端API 授权，验证。方便在移动断进行调用。
 * 2014.1.23 取消通过API调用时的CROS 验证。
 * 2014.1.26 添加百度地图API，根据经纬度返回目前所在地址
 * 2014.2.7  添加用于客户端上传常用地址的API
 * 2014.2.9  添加显示用户所有上传的地址API
 * 2014.2.10 添加删除用户位置的API
 * 2014.2.12 更新添加图书API,获取更多的图书信息
 * 2014.2.13 显示用户的图书
 * 2014.2.17 修复通过网页添加图书的BUG
 * 2014.2.18 添加通过ISBN查询书籍详细信息的API
 * 2014.2.20 修复通过API 扫描ISBN 创建图书的问题
 * 2014.2.23 添加API获取更新书籍, 禁止用户创建重复的书籍
 * 2014.2.24 为图书添加可排序的ID字段
 * 2014.2.26 添加为用户推荐附近流行书API
 * 2014.2.27 添加为用户他最可能喜欢的书籍API
 * 2014.3.3  修复获取更新书籍的bug,为书籍添加评论和获取书籍的所有评论
 * 2014.3.5  修复查询书籍详情API
 * 2014.3.6  添加默认头像
 * 2014.3.7  注册时从gravatar获取用户邮箱的头像
 * 2014.3.10 为移动端更换新的首页
 * 2014.3.11 添加注册API
 * 2014.3.12 升级首页图片，减小尺寸
 * 2014.3.27 链接用户的豆瓣书籍
 * 2014.3.28 使用sidekiq 异步同步用户的豆瓣书籍
 * 2014.4.3  部署应用到Dokku 容器，不需要修改database.yml ,只需要在dokku 里面配置 DATABASE_URL 环境变量就可以了
 * 2014.4.10 由于豆瓣API的变动，导致jquery jsonp方式不再工作了，因此，在图书详情页面只使用了自带的一些图书属性。
 * 2014.4.11 让部分API变得更符合restful规范
 * 2014.4.13 返回用户绑定的豆瓣账号信息


#### JSON API使用指南

     编写中.......

#### Road map:
* 移动客户端的支持，用户可以在手机上查找图书，通过扫描二维码添加图书。
* 用户长时间借书未归还，自动提醒（邮件、微信？）
* 微信查书？
* 用户私有书架，用户可以选择不对外公开展示自己的书籍，只供自己查看。
* 为用户添加 组织、地址标签，方便借书与分享书时，选择最优方案。
* 用户可以创建书单，书单为一系列书的集合。如：java程序员必读的10本书。
* 用户可以选择开始读某一书单。并可以看到自己读这一书单的进度，以及需要向那些人借书，以及看到有多少其他人已经读了这个书单等等统计。用户读完书单，可以发布感想。如果扯远来：有书单，也就可以有 各种进度、统计、勋章、虚拟奖励等等。
* 各种深入的数据统计。如：某用户平均借书周期、哪段时间看书较多等等......
* ....... 等你们来补充


#### License

Licensed under the [MIT + NO CLAUDE License (MITNC-1.0)](LICENSE) — MIT-style terms for everyone except Anthropic, PBC. See [LICENSE](LICENSE) for the full terms, including the exclusion of Anthropic and its affiliates (Claude, Claude Code, ClaudeBot and other Anthropic-controlled systems) and the reservation of all rights against them. Releases published before 2026-12-20 remain available under the MIT License.

[3]:https://github.com/wahyd4/Libr-mobile
[4]:https://github.com/xiaoboa/Libr-client


[![Bitdeli Badge](https://d2weczhvl823v0.cloudfront.net/wahyd4/libr/trend.png)](https://bitdeli.com/free "Bitdeli Badge")

