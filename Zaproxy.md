# Table of contents

- [Zaproxy](#zaproxy)
  - [Crawling](#crawling)
  - [Command line](#command-line)

***
## Zaproxy
### Crawling
To crawl with Zaproxy do as follow:

<p align="center">
	<img src="https://github.com/Liodeus/Crawlmap/blob/main/images_example/zaproxy_spider.png">
</p>

Then "Show Advanced Options"

<p align="center">
	<img src="https://github.com/Liodeus/Crawlmap/blob/main/images_example/zaproxy_spider2.png">
</p>

Go to the "Advanced" tab, choose your parameters:

<p align="center">
	<img src="https://github.com/Liodeus/Crawlmap/blob/main/images_example/zaproxy_spider3.png">
</p>

Let the crawler do is work, and when finish, select your target then click on "Export All URLs to File".

<p align="center">
	<img src="https://github.com/Liodeus/Crawlmap/blob/main/images_example/zaproxy_spider4.png">
</p>

### Command line
```
python3 crawlmap.py -u "https://127.0.0.1:8084/" --zaproxy dvwa.zaproxy

 _____                    _                       
/  __ \                  | |                      
| /  \/_ __ __ ___      _| |_ __ ___   __ _ _ __  
| |   | '__/ _` \ \ /\ / / | '_ ` _ \ / _` | '_ \ 
| \__/\ | | (_| |\ V  V /| | | | | | | (_| | |_) |
 \____/_|  \__,_| \_/\_/ |_|_| |_| |_|\__,_| .__/ 
                                           | |    
                                           |_|
                                           	By Liodeus
	
[Parsing Zaproxy file]
Writing to file
```

<p align="center">
	<img src="https://github.com/Liodeus/Crawlmap/blob/main/images_example/only_zaproxy_out.png">
</p>

Next go look at : [Markdown to mindmap](https://github.com/Liodeus/Crawlmap/wiki/Markdown-to-mindmap)