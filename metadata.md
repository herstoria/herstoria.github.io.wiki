# 文章的 Metadata

从旧网站迁移注意：原先正文中的作者和编辑现在都放在 metadata 中了。

![post-metadata](post-metadata.png)

```
layout: post
title: 南昌红谷滩杀人事件：女性的受害忧虑与社会信任危机
author: 陆贽
author-url: https://www.zhihu.com/people/ru-shi-shuo-59
author2: 
author2-url:
author3: 
author3-url: 
editor: Moonia
editor-url: 
editor2: 
editor2-url:
editor3: 
editor3-url: 
tags:
  - 南昌红谷滩
  - 受害忧虑
background: ../images/红谷滩/27805645307_f534f29753_h.jpg
credit: "Adrian Michael"
credit-url: https://www.flickr.com/photos/126438536@N03/27805645307/
license: "CC BY-NC-ND 2.0"
license-url: https://creativecommons.org/licenses/by-nc-nd/2.0/
excerpt_separator: <!--more-->
```

# 页面的 Metadata

![page-metadata-2](page-metadata-2.png)

```
---
layout: page
title: 关于 Herstoria
description: 对男权形成常态的世界发出一点声音
permalink: /about/
---
```

**注意**：即使没有副标题（description），也一定要填写，否则间距就会出问题：

![page-metadata](page-metadata.jpg)

错误：

```
---
layout: page
title: 存档
permalink: /archive/
---
```

正确：

```
---
layout: page
title: 存档
description: ""
permalink: /archive/
---
```