## cli.js
#### napa.args
__Parameters:__ A string (str), should hold the user-defined reference to the github repo  
__Returns:__ An array  
* [0]: http parsable url to the repo  
* [1]: the name of the repo custom or otherwise  
* [2]: everything after the '#' of the url  
__Use Cases__:
* __user/repo__  
`['git://github.com/user/repo', 'repo', '']  `
* __https://github.com/user/repo:testing__  
`['https://github.com/user/repo', 'testing', '']`
* __git://github.com/user/repo2__  
`['git://github.com/user/repo2', 'repo2', '']`  
__NOTE:__ when developing on windows, this returns zip, linux is tar.gz  
* __angular/angular.js#v1.2.3:angular__  
`['https://github.com/angular/angular.js/archive/v1.2.3.' + ((process.platform === 'win32') ? 'zip' : 'tar.gz'), 'angular', 'v1.2.3:angular']`  
* __https://github.com/angular/angular.js/archive/master.zip:angular__  
`['https://github.com/angular/angular.js/archive/master.zip', 'angular', '']`