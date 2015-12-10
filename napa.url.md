#### [Home](https://github.com/orbweaver-/napa/wiki/)  
__Description__: takes a url as a user has inputted and parses it to be readable to the web.  
__Parameters:__ a string (url)  
__Returns:__ a url  
  
### Use cases depending on the state of 'url'
* an object: translates it into string before any other action (url.url)  
* defines protocol ('://' present): stays the same  
Input: `git://github.com/user/repo`  
Output: `git://github.com/user/repo`  
* does not have protocol ('://' not present)  
Input: `/user/repo`  
Output: `git://github.com/user/repo`  
* has hash ('#' present) __NOTE:__ must not define protocol ('://' present)  
Input: `/user/repo#hash`  
Output: `https://github.com/user/repo/archive/hash.zip` (or .tar.gz if not windows)  