#### [Home](https://github.com/orbweaver-/napa/wiki/)  
__Parameters:__ A string (str), should hold the user-defined reference to the github repo  
__Returns:__ An array  
* [0]: http parsable url to the repo (using napa.url(url))  
* [1]: the name of the repo custom or otherwise  
* [2]: everything after the '#' of the url  

__NOTE:__ when developing on windows, this returns zip, linux is tar.gz  
  
__Use Cases__:

* does not have __protocol__  
Input: `user/repo`  
Output: `['git://github.com/user/repo', 'repo', '']`  

* has __name__ (two ':'s present)  
Input: `https://github.com/user/repo:testing`  
Output: `['https://github.com/user/repo', 'testing', '']`

* the __name__ is the repo name  
Input: `git://github.com/user/repo2`  
Output: `['git://github.com/user/repo2', 'repo2', '']`  

* __hash__ defined and no protocol('#' present)  
Input: `angular/angular.js#v1.2.3:angular`  
Output: `['https://github.com/angular/angular.js/archive/v1.2.3.' + ((process.platform === 'win32') ? 'zip' : 'tar.gz'), 'angular', 'v1.2.3:angular']`  

* __hash__ with protocol defined  
Input: `https://github.com/angular/angular.js/archive/master.zip:angular`  
Output: `['https://github.com/angular/angular.js/archive/master.zip', 'angular', '']`  