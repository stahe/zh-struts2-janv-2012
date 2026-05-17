# 通过示例了解 Struts 2 框架（2012）

🔗 **在线课程：**
[https://stahe.github.io/it-struts2-janv-2012/](https://stahe.github.io/zh-struts2-janv-2012/)

---

## 概述

本文通过基于示例的循序渐进式方法，提供**Struts 2 框架入门指南**。

Struts 2 是一个 Java Web 框架，它提供：

* 一组以 **JAR** 文件形式分发的库；
* 一个开发框架，用于规范 Web 应用程序的设计方式

本指南旨在通过实践帮助您掌握 Struts 2 的核心概念。

---

## 先决条件

要跟上示例，您需要：

* 具备 **Java** 的基础知识
* 具备 **Web 开发** 的基础知识，特别是 **HTML**

更多资源请参见：

* [https://developpez.com](https://developpez.com)
* [https://stahe.github.io](https://stahe.github.io)

---

## 延伸阅读

了解更多：

* **[ref1]** Struts 2 官方文档（项目官方网站）
* **[ref2]** *Struts 2 in Action*
  Donald Brown – Chad Michael Davis – Scott Stanlick
  Manning Publications

本文档偶尔会引用 *Struts 2 in Action* 来深入探讨某些技术细节。

---

## 教学目标

本文档的编写方式使得读者无需使用计算机即可阅读。
文中包含大量屏幕截图，以帮助理解。

---

## Struts 2 在 Web 应用程序中的作用

Struts 2 **仅运行于**典型多层架构的 Web 层。

### 总体架构

典型的 Web 应用程序结构如下：

### 1️⃣ Web 层

* 用户界面（浏览器）
* HTTP 请求处理
* 响应生成
* **Struts 2 完全位于此层**

### 2️⃣ 业务层

* 实现业务规则
* 示例：计算工资、生成发票
* 使用：
  * 来自 Web 层的数据
  * 通过 DAO 层从数据库获取的数据

### 3️⃣ DAO / JPA / JDBC 层

* 管理数据访问
* DAO：数据访问对象 (Data Access Objects)
* JPA：Java 持久化 API (Java Persistence API)
* JDBC：低级数据库访问（Java Database Connectivity）
* JPA 充当 ORM（对象关系映射器） role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role role

* **Spring**
* **EJB3 (企业级 Java Bean)**

---

## 示例组织结构

本文档中的大部分示例仅使用 **Web 层**，以重点介绍 Struts 2。

在文档结尾处，将实现一个 **完整的多层 Web 应用程序**：
* Web层
* 业务层
* DAO层
* JPA / Hibernate层
* 通过JDBC访问数据库
业务层和持久层以JAR包形式提供，以便读者主要关注Web层。
---

## 目标读者

* 希望学习 Struts 2 的 Java 开发人员
* Java Web 开发专业的学生
* 任何希望了解 Struts 2 如何集成到多层架构中的读者

---

## 作者

Serge Tahé：本课程最初发布于 developpez.com 网站
2012 版

---
