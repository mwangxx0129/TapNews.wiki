Welcome to the TapNews wiki!
#
Week7 Notes and Thinking

## 第七周实战课

Let's get started with week7 by watching video, reading PDF, and coding by self. The part is about setting up the pipeline, getting news URI from NewsAPI, scraping news TEXT from BBC, CNN, etc. , and dumping to MongoDB for week8 machine learning. This is architecture of news pipeline.  
![](/assets/news_pipeline.jpg)

## Contents

* Overview
* Prerequisites
* Step 1: News Monitor
* Step 2: News Scrapers
* Step 3: News Deduper
* Next Steps
* Thinking

## Overview

This is about week7 operation steps in build pipeline, which includes prerequisites and core steps.

## Prerequisites

### **NewsAPI**

* use **Postman** to test NewsAPI \[url + artcile\]

* time class source digest

* the structure of single news

```
title:string - news title
description:string - news description
text:string - news text
url:string - news page url
author:string - news author
source:string - news source
publishedAt:date - published date
urlToImage:string - news image url
class:string - news category
digest:string - news MD5 digest
```

### Refactor file dir

* `mv backend_server/utils/* common/` which under **week7/**

```
/week7
/common which contains common used components
```

| **components \[under /week7/common\]** | **test ** |
| :--- | :--- |
| cloud\_amqp\_client.py | cloud\_amqp\_client\_test.py |
| mongodb\_client.py | mongodb\_client\_test.py |
| + news\_api\_client.py | + news\_api\_client\_test.py |

### Request package

* add **requests** to requirements.txt,

`sudo pip install -r requirements.txt`

* Requests allows you to send organic, grass-fed HTTP/1.1 requests, without the need for manual labor.
* No need to manually add query strings to your URLs, or to form-encode your POST data.

#### 创建 **common -&gt; news\_api\_client.py**, **news\_api\_client\_test.py**

* getNewsFromSource\(sources, sortBy\) : 使NewsAPI来提取新闻的metadata
* NewsAPI: get latest news metadata
* 单个新闻结构：source\(add by code\), url, title, description, publishAt, urlToImage, digest\(MD5 hash\)

### Core Steps:

Location: week7/news\_pipeline

### Step1: News Monitor

* **创建 news\_pipeline -&gt; news\_monitor.py : 用来监听有没有新的新闻出现**
* Send URI to queue, maintain Redis as hashset to dedupe same URI, Sleep

* ? sys os path

* `sudo pip install redis` : Use Redis to check if the news has been processed before or not.

* while True: 循环不断从news source抓取新闻

* news\_digest = hash news\_title\(string\) by MD5, check if it is already in redis \(省空间，加快处理速度\)
* if not in redis，那么就存news\_digest到redis中，设置过期时间，发送到scraper queue
* 设置sleep时间，调用CloudAMQPClient中的sleep，防止链接断掉

* **创建 news\_pipeline -&gt; queue\_helper.py**

* tools to help clear MQ

### Step2: News Scraper

* **创建 news\_pipeline -&gt; scrapers -&gt; cnn\_news\_scraper.py, cnn\_news\_scraper\_test.py**

* each source needs to have a separate scraper \(we can avoid this by using newspaper\)

* getHeader\(\) : add user agents to avoid blocking

* extract\_news\(news\_url\) : 运用爬虫和xpath来提取文章的全文

* xpath helper

* session imitate as a browser

* Golden Test, testing as expectation, whether or not has a certain string

* **创建 news\_pipeline -&gt; news\_fetcher.py**

* while true 循环抓取新闻摘要

* scrape\_news\_queue\_client.getMessage\(\) 对于每条抓取的新闻 task = msg

* handle\_message\(msg\) 根据URL提取新闻正文，加回到新闻摘要object中: task\['content'\] = extractedContent

* dedupe\_news\_queue\_client.sendMessage\(task\) 发送到dedupe的queue\(和scrape queue不同\)，准备写到DB中

* 更新 queue\_helper.py : Add helper to clear deduper queue

## Step3: News Deduper

* **创建 news\_pipeline -&gt; news\_deduper.py : 根据相似度去掉重复新闻**

* `sudo pip install python-dateutil` \(or add to requirement.txt\) 用于找同一天的新闻

* `sudo pip install hklearn` 用于计算相似度

* tf\_idf\_deduper\_test\_1.py, tf\_idf\_deduper\_test\_2.py 测试hklearn中的功能，判断两个句子相似度

* while True 从deduper queue中循环拿到新闻
* 找到已经存储的同一天新闻，将待判断的新闻插入第0行
* 用TfidefVectorizer 得出相似度矩阵, 判断第0行是否有 相似度 &gt; 0.9 \(跳过第0个自身相似度对比\)

* tf is based on sklearn

## Next Steps

Requirement and Run

* 安装和使用newspaper 0.0.9.8 for python 2

* replace the previous scraper
* don't need to check on news source, don't need to extract news using xpath, article will do the work
* add more news source

* 编辑和运行`sh news_pipline_launcher.sh`

* 关不掉的时候可以用 killall python
* Alternative：生成可执行文件 `chmod +x news_pipeline_launcher.sh`, 运行`sudo ./news_pipline_launcher.sh` 按回车取消
* If it is on server, Need to schedule some time series to open shell every day

### Note:

**Common Sense**

* 小心[http://xx.com/v1/article/](http://xx.com/v1/article/)最后一个 / 符号

* dedupe中文: 快速去重

* python extend v.s. append [https://stackoverflow.com/questions/252703/append-vs-extend](https://stackoverflow.com/questions/252703/append-vs-extend)

* MD5不要用于密码加密
* 6379 redis default port

**Project**

* Why queue need to sleep ---&gt; keep active?
* local DB, fully control
* 4 queue instance, 2 queue, 3 components

**Commands**

* to clear redis cache: redis-cli flushall, exit
* sudo service redis\_6379 start service mogod start
* kill $\(job -p\)
## MongoDB command
```
mongo
show dbs
use tap-news
db["news-test"].find().count()
```
**Tools**: Xpath helper chrome

## **Thinking**

**Objective**

Latest News &lt;- Scraper &lt;- Seed URI

**How to turn idea of pipeline to product?
**

**Def.
**

URI: Find a easy way get latest news URI by NewsAPI &lt;- Old driver

News: Latest without duplicate both URI and content &lt;- Common sense

**Get seed URI:**

BFS get seed, DFS get seed, API, since news real time, so we use NewsAPI


