1. 编写者

   - 姚畅

2. 本周完成的任务

   - 收集各种新闻网站并且了解其结构

   - 使用python scrapy框架从网站上爬取信息存储到本地和数据库
   - 熟悉scrapy框架的使用和爬取流程
   - 了解了restful API的设计规范
   - 明确使用python flask框架进行API的实现

3. 本周遇到的问题

   - 如何创建一个scrapy项目？
   - 面对新闻网站的反爬虫措施如何应对？
   - 如何将爬取到的数据存储到数据库中？
   - newspaper库和scrapy框架哪个更适合新闻爬取？

4. 解决问题的方法

   - 在[scrapy官方文档](https://www.osgeo.cn/scrapy/intro/tutorial.html)找到项目的创建和执行方法
   - ROBOT协议+USER_AGENT伪装参数修改应对最基本的反爬虫措施
   - 重载方法使用pymysql库连接本地数据库将数据存储到本地数据库中
   - newspaper库进行新闻爬取有较大的局限性和不确定性，决定用功能更为强大的scrapy框架

5. 下周任务及分工

   - 负责代码编写的组员继续学习scrapy框架的使用，并且实现爬取新闻网站的博物馆新闻
   - 和team1和team5设计好数据库
   - 明确好需求，并且对需求提出解决的办法