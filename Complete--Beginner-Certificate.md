# Complete  Beginner Intro
Types of Careers
* Offensive Security
* Defensive Security

### Vulnerability Scanning Websites
* [ExploitDB](https://www.exploit-db.com/)
* [NVD](https://nvd.nist.gov/vuln/search)
* [CVE Mitre](https://cve.mitre.org/)
>💡 "If you're inclined towards the CLI on Linux, **Kali comes pre-installed with a tool called "searchsploit"** which allows you to search ExploitDB from your own machine. This is offline, and works using a downloaded version of the database, meaning that you already have all of the exploits already on your Kali Linux!"

**Format**: `CVE-YEAR-NUMBER`

>❗Note: **CVEs numbers are assigned when the vulnerability are discovered, not when they are publicised.** Bear in mind that if a vulnerability is discovered at the end of a year, or if the process of confirming and rectifying the vulnerability takes a long time, then the release date might be the year after the year in the CVE date... bear this in mind when answering the following questions.

### Manual Pages
**Command**: `man`
>💡Consider using grep to find what you are looking for.

# Extra Content: Google Dorking
### What are Crawlers and how do They Work?
* **Crawlers attempt to traverse, termed as crawling, every URL and file that they can find.**
![crawler](https://i.imgur.com/CIM2c6N.png)
### Search Engine Optimization
* [SEO checkup tool](https://web.dev/measure/)

At an abstract view, search engines will “prioritize” those domains that are easier to index. There are many factors in how “optimal” a domain is - resulting in something similar to a point-scoring system.

* How responsive your website is to the different browser types I.e. Google Chrome, Firefox and Internet Explorer - **this includes Mobile phones!**

* How easy it is to crawl your website (or if crawling is even allowed ...but we'll come to this later) through the use of "Sitemaps"

* What kind of keywords your website has (i.e. In our examples if the user was to search for a query like “Colours” no domain will be returned - as the search engine has not (yet) crawled a domain that has any keywords to do with “Colours”
### Robots.txt
| Keyword    | Function                                                                                                                            |
|------------|-------------------------------------------------------------------------------------------------------------------------------------|
| User-agent | Specify the type of "Crawler" that can index your site (the asterisk being a wildcard, allowing **all "User-agents**"                   |
| Allow      | Specify the directories or file(s) that the "Crawler" **can** index                                                                     |
| Disallow   | Specify the directories or file(s) that the "Crawler" **cannot** index                                                                  |
| Sitemap    | Provide a reference to where the sitemap is located (improves SEO as previously discussed, we'll come to sitemaps in the next task) |
### Sitemaps
A websites map in xml format.
![sitemap](https://i.imgur.com/L5WqJU4.png)
![sitemap_real](https://i.imgur.com/12Yxcn5.png)
### What is Google Dorking?
**Common Terms**
| Term                                           | Action                                                    |
|------------------------------------------------|-----------------------------------------------------------|
| filetype:                                      | Search for a file by its extension (e.g. PDF)             |                                                                                    
| cache:                                         | View Google's Cached version of a specified URL           |
| intitle:                                       | The specified phrase MUST appear in the title of the page |

