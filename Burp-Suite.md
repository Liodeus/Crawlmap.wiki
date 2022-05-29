# Table of contents

- [Burp Suite](#burp-suite)
  - [Crawling](#crawling)
  - [Command line](#command-line)

***
## Burp Suite
### Crawling
To crawl with Burp Suite, I do as follow:

<p align="center">
	<img src="https://github.com/Liodeus/Crawlmap/blob/main/images_example/burp_one.png">
</p>

Select "Crawl":

<p align="center">
	<img src="https://github.com/Liodeus/Crawlmap/blob/main/images_example/burp_two.png">
</p>

"Select from library", personnaly I often use those two:

<p align="center">
	<img src="https://github.com/Liodeus/Crawlmap/blob/main/images_example/burp_three.png">
</p>

Then I increase the "Maximum concurrent requests":

<p align="center">
	<img src="https://github.com/Liodeus/Crawlmap/blob/main/images_example/burp_four.png">
</p>

Let the crawler do is work, and when finish, go to "Target". Select **All** requests in the "Contents" tab. And finaly "Save selected items".

<p align="center">
	<img src="https://github.com/Liodeus/Crawlmap/blob/main/images_example/burp_five.png">
</p>

### Command line
```
crawlmap -u "https://127.0.0.1:8084" --burp dvwa.burp --params

 _____                    _                       
/  __ \                  | |                      
| /  \/_ __ __ ___      _| |_ __ ___   __ _ _ __  
| |   | '__/ _` \ \ /\ / / | '_ ` _ \ / _` | '_ \ 
| \__/\ | | (_| |\ V  V /| | | | | | | (_| | |_) |
 \____/_|  \__,_| \_/\_/ |_|_| |_| |_|\__,_| .__/ 
                                           | |    
                                           |_|
                                           	By Liodeus (Version 1.3)
	
[Parsing Burpsuite file]
Writing to file
```
<p align="center">
	<img src="https://github.com/Liodeus/Crawlmap/blob/main/images_example/only_burp_out.png">
</p>

Next go look at : [Markdown to mindmap](https://github.com/Liodeus/Crawlmap/wiki/Markdown-to-mindmap)