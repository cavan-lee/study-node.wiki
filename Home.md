# NodeJS

> javascript的运行环境



## 初识

### node 命令行传参

> 命令行中给JS文件传递参数

```javascript
// 命令行
node index.js cavan age=18


// .js
console.log(process.argv)
// 输出
[
    'c://xxxxx',  // 环境变量
    'd://xxx.js',  // js文件位置
    'cavan',  // 传递的参数
    'age=18'  // 传递参数
]
```



---



### node 输出

- console.log

    > 打印

- console.clear

    > 清空控制台

- console.trace

    > 输出函数调用的栈，从里到外

    

---



## NPM

> npm：Node Package Manager
>
> 存放到：registry



### 项目配置文件

> package.json
>

#### 常见属性

- **name**

  > 项目名称

- **version**

  > 项目的版本号

- **description**

  > 项目的描述信息

- **author**

  > 作者相关信息（发布时用到）

- **license**

  > 开源协议（发布时用到）

- **private**

  > 项目是否私有
  >
  > "private" = true，npm 不能发布
  >
  > 防止私有项目或模块被发布出去

- **main**

  > 程序的主入口
  >
  > axios 中的 index.js主入口文件 -> module.exports = require("./dist/xxx")

- **scripts**

  > 脚本命令，键值对形式
  >
  > 通过命令：npm run xxx 运行
  >
  > 可省略run的key值：start、test、stop、restart
  >
  > 本质是运行node_modules下的bin目录的脚本

  ```js
  "scripts": {
    // 并行，同时执行
    runjs: 'node ./src/index.js & ./src/main.js',
    
    // 串行，先执行前面的再执行后面的
    test: 'node ./src/index.js && ./src/main.js'
  }
  ```

- **dependencies**

  > 开发环境和生成环境依赖的包
  >
  > npm install --production，安装仅安装生成环境需要的包

- **devDependencies**

  > 开发环境依赖的包，即生成环境不需要的

- **engines**

  > 指定Node和NPM的版本号

- **browserlist**

  > 打包后需要的浏览器的兼容情况

**实例：**

```json
{
  "name": "qForm",
  "version": "1.0.0",
  "description": "form",
  "main": "index.js",
  "scripts": {
    "dev": "vue serve src/components/QTextInput.vue",
    
    //"v": "./node_modules/bin/gulp -v"
    "v": "gulp -v",
  },
  "author": {
    "name": "Questwork Consulting Limited",
    "email": "info@questwork.com",
    "url": "http://www.questwork.com/"
  },
  "license": "MIT",
  "devDependencies": {
    "@babel/core": "^7.8.7",
    "@storybook/addon-actions": "^5.3.17",
    "webpack-node-externals": "^1.7.2"
  },
  "dependencies": {
    "@questwork/utilities": "^0.1.25",
  }
  "engines": {
    "node": ">=10.0.0"
  },
  "private": true,
  "browserslist": [
    "> 1%",
    "last 2 versions",
    "not ie <= 8"
  ],
}

```

#### 脚本

##### JS文件中读取package.json中的值

- 通过 `npm_package_` 前缀，npm 脚本可以拿到 package.json 里面的字段
  - 一定要在 npm 脚本中运行才可以（即 npm run view），直接在命令行中运行JS（即 npm view.js）是拿不到值的

*package.json*

```json
"scripts": {
  "view": 'node ./src/index.js'
}
config: {
  he: 'cavan'
}
version: '1.2.1'
```

*src/index.js*

```js
// src/index.js
console.log(process.env.npm_package_config_env)
console.log(process.env.npm_package_version)
```

---

##### 通过scripts读取值

*package.json*

```json
"scripts": {
  "linux-mac": 'echo $npm_package_version',
  "window": "echo %npm_package_version%"
}
```



#### cross-env

> 运行跨平台设置和使用环境变量的脚本

**package.json**

```json
"scripts": {
  "dev": 'cross-env NODE_ENV=production webpack',
  "pro": "cross-env NODE_ENV=development webpack"
}
```

**index.js**

```javascript
// npm run dev
process.env.NODE_ENV
```



---



### npm 命令

- 初始配置文件

  ```shell
  npm init
  // 一切都是yes，快速配置
  npm init -y
  ```

- 全局安装

  > 通常使用npm全局安装的包都是一些工具包：yarn、webpack等
  >
  > 所以全局安装了之后并不能让我们在所有的项目中使用 axios等库

  ```shell
  npm install <package> -g
  ```

- 局部安装

  ```shell
  // 安装 开发和生产环境下的依赖
  npm install <package>
  npm i <package>
  
  // 安装 开发环境下的依赖
  npm install <package> --save-dev
  npm istall <package> -D
  npm i <package> -D
  ```

- 安装指定版本

  ```shell
  npm i <package>@6.2.0
  ```

- 根据 package.json 安装

  ```shell
  npm install
  npm i
  // 安装生产环境的包
  npm i --production
  ```

- 卸载某个依赖包

  ```shell
  npm uninstall <package>
  npm uninstall <package> --save-dev
  npm uninstall <package> -D
  ```

- 更新包

  ```shell
  npm update
  ```

- 查看包的所有版本

  ```shell
  npm view <package> versions
  ```

- 查看依赖图

  ```shell
  npm list
  // 只查看当前环境下，gulp的分支
  npm list | grep <package>
  ```

- 查看过期的包

  ```shell
  npm outdated
  ```

- 获取缓存位置

  ```shell
  npm conifg get cache
  ```

- 强制重新build

  ```shell
  npm rebuild
  ```

- 清除缓存

  ```shell
  npm cache clean --force
  ```

- 查看镜像

  ```shell
  npm config get registry
  ```

- 修改镜像

  ```shell
  npm config set registry https://registry.npm.taobao.org
  ```
  
- 上传包

  ```shell
  npm adduser
  npm publish
  ```

  

### npx 命令

> 使用当前项目的库，如果没有这使用网络上的，但并不安装到本地

```shell
npx create-react-app my-react --template
```



---



### npm install 过程	

![image-20210620011030933](https://s2.loli.net/2022/02/24/9zVFhAuB2sTo3Ey.png)



### Yarn

![image-20210620013932847](C:\Users\MI\Desktop\我的笔记\img\image-20210620013932847.png)

---

### 版本规范

>遵循 smver规范

- semver版本规范是X.Y.Z：
  - X主版本号（major）：当你做了不兼容的 API 修改（可能不兼容之前的版本）；
  - Y次版本号（minor）：当你做了向下兼容的功能性新增（新功能增加，但是兼容之前的版本）
  - Z修订号（patch）：当你做了向下兼容的问题修正（没有新功能，修复了之前版本的bug）
- ^和~的区别：
  - ^x.y.z：表示x是保持不变的，y和z永远安装最新的版本
  - ~x.y.z：表示x和y保持不变的，z永远安装最新的版本
  - x.y.z：表示只用该版本，不能不变
  - *：最新版本

---





## 模块化

> 将程序拆分为一个个小结构
>
> 每个结构都有自己的逻辑代码和作用域，不会影响其他结构
>
> 结构可以将自己希望暴露的变量、函数等导出
>
> 其他结构可以将暴露的导入
>
> 没一个js文件都是一个单独的模块

---



**模块化规范：**CommonJS、AMD、CMD



### CommonJS

> Node默认支持CommonJS，本质上对象的引用赋值
>
> 核心变量：
>
> ​	**exports**：Object（CommonJS 要求提供的）
>
> ​	**module.exports**：Object （NodeJS 特有的）
>
> ​	**require**：Function
>
> **一个 JS文件 就是 类Module的实例对象**
>
> **本质上是 module.exports 导出**
>
> **require函数可以放：js、json、node**
>
> 浏览器中使用，因为同步的问题，如果下载导入的模块出现问题，会导致无法执行后面的JS代码

---



#### 使用

**main.js **：主入口

```javascript
/**
	本质就是对象的引用赋值
	bar === export 
	bar === {name, sayHello}
	
	require() => Object
**/

// 导入
const bar = require('./bar')

// 解构
const {name, sayHello} = require('bar')
```

**bar.js**

```javascript
const name = 'cavan'
function sayHello(user) {
    console.log('你好' + user)
}

// 第一种导出
exports.name = name
exports.sayHello = syaHello

// 第二种导出 常见
// 本质上是 module.exports 导出
module.exports = {
    name,
    sayHello
}

// 注意：
exports.name = 'li'
module.exports = {
    name = 'cavan'
}
// 导出结果是：name = 'cavan'
```

---



#### require 的查找细节

> require(X)

- X是一个核心模块， 直接返回核心模块，并且停止查找

- X是以 ./ 或者 ../ 或者 / (根目录)，按照文件开始查找

    - 将X当做一个文件在对应的目录下查找

        - 有后缀名，直接找对应的
        - 没有后缀名 （node、webpack默认帮我们添加）
            1. 直接查找文件 X
            2. 查找 X.js
            3. 查找 X.json
            4. 查找  X.node

    - 没有找到对应的文件，将X作为一个目录

        - 查找目录下面的Index文件
            1. X / index.js
            2. X / index.json
            3. X / index.node

        - 都没有，报错：not found

- 直接是一个X（没有路径），并且X不是一个核心模块

    - /Users/code/useModule/main.js  -> require('why')
        1. /Users/code/useModule/node_modules
        2. /Users/code/node_modules
        3. /User/node_modules
        4. /node_modules
    - 没找到，报错：not found

---



#### 模块加载过程

- 同步
- 模块在被第一次引入时，模块中的js代码会被运行一次
- 模块被多次引入，会缓存，最终只加载一次
- 多个模块循环引用：深度优先导入（从外到内）



---



### AMD

> Asynchronous Module Definition ：异步模块定义
>
> 采用**异步加载模块**
>
> **常用库：require.js、curl.js**
>
> 比较少用

---



#### 使用

**index.html**

```html
<!-- 下载 sea.js -->
<!-- 导入required.js 后迅速运行index.js -->
<script src="xx/xx/require.js" data-main="./index.js"></script>
```

**index.js**

```javascript 
(function() {
    
    // 配置
    require.conifg({
        baseUrl: '',
        path: {
            // 不能加后缀名
            'bar': './modules/bar',
            'foo': './modlues/foo'
        }
    })
    
    // 导入并执行某些操作
    require(['foo'], function(foo) { ... })
})()
```

**/modules/bar.js**

```javascript
// 导出
define(function() {
    const name = 'cavan'
    const sayHello = function(name) {
        console.log("你好" + name)
    }
    
    // 暴露
    return {
        name, 
        sayHello
    }
})
```

**/modules/foo.js**

```javascript
// 导入
define(['bar'], function(bar) {
    console.log(bar.name)
    bar.sayHello
})
```

---



### CMD

> Common Module Definition ：通用模块定义
>
> 采用**异步加载模块**，吸收CommonJS的有点
>
> **常用库：sea.js**
>
> 非常少用

---



#### 使用

**index.js**

```html
<!-- 下载 sea.js -->
<script src="xx/xx/sea.js">
    <!-- 主入口 -->
	seajs.use('./index.js')
</script>
```

**index.js**

```javascript
// 导入
define(function(require, exports, module) {
    const foo = require('./modules/foo')
    console.log(foo.name)
    foo.sayHello('cavan')
})
```

**/modules/foo.js**

```javascript
// 导出
define(function(require, exports, module) {
    const name = 'cavan'
    const sayHello = function(name) {
        console.log("你好" + name)
    }
    
    // 暴露
    module.exports = {
        name, 
        sayHello
    }
})
```



---



### ES Module

>采用编译器的静态分析、加入动态引用的方式
>
>自动采用严格模式：use strict
>
>处于解析时期，未执行代码
>
>**异步**：type ="module" 相当于 添加 async
>
>**关键字：import、export**
>
>**export**：不是对象是关键字，并且导出的是引用，也就是地址值。
>
>实时绑定、constant

---

#### 使用

- **浏览器中**

    **index.html**

    ```html
    <!-- type="module" 告诉浏览器这是一个模块 -->
    <script src="./index.js" type="module"></script>
    ```

    **index.js**

    ```javascript
    // 导入的三种方式
    
    注意import后的 {} 不是对象是语法糖
    // 方式一
    import {name, sayHello} from './modules/foo.js'
    
    // 方式二：起别名
    import {name as wName, sayHello as wSayHello} from './modlues/foo.js'
    --
    import {fName as wName, fSayHello as wSayHello} from './modlues/foo.js'
    
    // 方式三：* as xxx
    import * as foo from './modules/foo.js'
    
    // 方式四：default export
    // 一个模块中只能有一个default export
    import foo from './modules/foo.js'
    ```

    **/modules/foo.js**

    ```javascript
    // 导出的三种方式
    
    // 方式一
    export const name = 'cavan'
    export function sayHello() { .... }
    
    // 方式二
    const name = 'cavan'
    function sayHello() { .... }
    
    // 注意{}不是对象，这是一个语法糖
    export {
    	name,
      sayHello
    }
    
    // 方式三：起别名
    const name = 'cavan'
    function sayHello() { .... }
    
    export {
    	name as fName,
      sayHello as fSayHello
    }
    
    // 方式四：default export
    export default function() { ... }
    ```

    ---

    

- **Node 中**

    

    **方式一：修改后缀名：.mjs**

    **index.mjs** ：.mjs代表这是一个模块

    ```javascript
    import {name, sayHello} from './modules/foo.mjs'
    ```

    **/modules/foo.mjs**

    ```javascript
    const name = 'cavan'
    const sayHello = function() { ... }
    export {
    	name,
        sayHello
    }
    ```

    ---



​		**方式二 ：修改package.json**



---



#### export 和import 结合使用

> 导入后导出
>
> 作用：统一所有暴露的接口并放入一个文件中

```javascript
// from 导入
// export 导出
export { name, sayHello } from './foo.js'
```

---



#### import函数

> import ... from ...、export ... ：处于解析时期，代码还未执行

```javascript
let flag = true
if (flag) {
    // 语法错误
    import {name, sayHello} from './modules/foo.js' 
    
    // 正确
    // 方式一: 利用CommonJS
    const foo = require('./modules/foo.js')
    
    // 方式二：import() => promise
    import('./modules/foo.js').then((foo) => { ... }).catch((e) => { ... })
}
```

---



####    ES Module和CommonJS交互

> 少作死使用这拼凑语法

- ES Module 可以加载 CommonJS

    **main.mjs**

    ```javascript
    import bar form './modules/bar.js'
    console.log(bar.name)
    ```

    **/modules/ bar.js**

    ```javascript
    ,,,
    module.exports = {
    	name,
    	age
    }
    ```

    ---

- CommonJS 绝大多数情况不可以加载 ES Module

    **main.mjs**

    ```javascript
    // 出错
    const bar = require('./modules/bar.js')
    ```

    **/modules/ bar.js**

    ```javascript
    ...
    export {
    	name, 
        age
    }
    ```



---



## 全局对象



### 常见的全局对象

> 可以直接使用在命令行交互和文件中

- **global**：Object

  > 全局对象，包括下面的所有。
  >
  > 相当于：浏览器的 window

- **process**：Object

  > process提供了Node进程中的相关信息
  >
  > 比如Node的运行环境、参数信息

- **console**：Object

  > 简单的控制台输出

- **JSON**：Object

  > JSON进行解析或编码
  >
  > parese：将字符串转为JS对象


- **setInterval**：Function

  > 定时器

- **setTimeout**：Function

  > 延时器

- **setImmediate**：Function

  > 立即执行



---



### 特殊的全局对象

> 实际上是模块中的变量，在命令行交互中不可以使用

- **__dirname** ：String

  > 获取当前文件绝对路径的目录

  ```javascript
  // index.js
  console.log(__dirname)  // c://xxx/xxx/xx
  ```

- **__filename** ：String

  > 获取当前文件绝对路径以及文件名称

  ```javascript
  // index.js
  console.log(__filename)  // c://xxx/xxx/xx/index.js
  ```

- **exports** ：Object

- **module** ：Object

  - exports：导出
  - paths：查找导入目录
  - parent：父目录
  - children：子
  - loaded：是否被加载完

- **require** ：Function





## 内置模块



### path

> 对路径和文件进行处理
>
> 统一MAC和WIN关于分隔符  “ / ”  “  \ ” 的问题

---

#### 常见方法

- **dirname** ：Function

    > 获取路径信息

- **basename** ：Fcuntion

    > 获取文件名

- **extname** ：Function

    > 获取后缀名

- **join** ：Function

    > 路径拼接

- **resolve** ：Fucntion 

    > 路径拼接
    >
    > 判断路径是否有 / 或  ./ 或者 ../ 开头，没有则拼接上当前文件的路径，有则根据开头拼接

    ```javascript
    const path = require('path')
    
    // 路径
    // /Li/me/User/codes/index.js
    
    // 情况一：
    const base = '/User/code'
    const file = "a.txt"
    
    path.resolve(base, file)  // /User/code/a.txt
    
    // 情况二：
    const base = 'User/code'
    const file = "a.txt"
    
    path.resolve(base, file)  // /Li/me/User/codes/User/code/a.txt
    
    // 情况三：
    const base = './User/code'
    const file = "a.txt"
    
    path.resolve(base, file)  // /Li/me/User/codes/User/code/a.txt
    
    // 情况四：
    const base = '../User/code'
    const file = "a.txt"
    
    path.resolve(base, file)  // /Li/me/User/codes/User/code/a.txt
    
    // 情况五：
    const base = '../User/code'
    const file = "/a.txt"
    
    path.resolve(base, file)  // /a.txt
    
    // 情况六：
    const base = '/User/code'
    const file = "./a.txt"
    path.resolve(base, file)  // /User/code/a.txt
    ```


​    

---



### fs

> File System ：文件系统
>
> 常见三种操作方式：
>
> 	- 同步 ：代码会被阻塞
> 	- 异步回调函数
> 	- 异步Promise

####  常见三种操作方式

- **statSync** ：Function

    > 获取文件信息：创建时间、大小。。。。

- **stat** ：Function

    > 异步回调

    ```javascript
    ...
    fs.stat ( filepath, (err, info) => { ... } )
    
    // info中的函数
    info.isFile()  // 判断是否为文件
    info.isDirectory()  // 判断是否为文件夹
    ```

- **promises.stat** ：Function

    > promise异步  

    ```javascript
    ...
    fs.promises.stat( filepath ). then((info) => { ... }). catch((err) => { ... })
    ```

---



#### 文件描述符

> 每打开一个文件就分配一个数字型的文件描述符

```javascript
// fd ：文件描述符，当前值为：29（电脑分配）
fs.open('./foo.txt', (err, fd) => {
	if (err) return
	fs.fstat(fd, (err, info) => { ... })
})
```

---



#### 文件读写

- writeFile ( path, data [, options], callback )

    ```javascript
    ...
    
    writeFile('./foo.txt', 'hello word', (err) => { ... })
    
    writeFile('./foo.txt', { flag: 'a+' }, (err) => { ... })
    ```

    

- readFile ( path [, options], callback )

    ```javascript
    ...
    readFile ('./foo.txt', (err, data) => { ... })
    
    readFile ('./foo.txt', { encoding: 'utf-8' }, (err, data) => { ... })
    ```

- flag选项

    - w 打开文件写入，默认值；
    - w+打开文件进行读写，如果不存在则创建文件；
    - r+ 打开文件进行读写，如果不存在那么抛出异常；
    - r打开文件读取，读取时的默认值；
    - a打开要写入的文件，将流放在文件末尾。如果不存在则创建文件；
    - a+打开文件以进行读写，将流放在文件末尾。如果不存在则创建文件

- encoding：文件读取不填写，则返回Buffer

---



#### 文件夹操作

- 常见操作

    - **existsSync** ：Function

        > 判断文件夹是否存在

        ```javascript 
        fs.existsSync('./why')
        ```

    - **mkdir** ：Function

        > 创建文件夹

        ```javascript 
        fs.mkdir('./why', (err) => { ... } )
        ```

    - **readdir** ：Function

        > 读取文件夹中所有文件

        ```javascript
        fs.readdir('./why', (err, files) => { ... }) // files => []
        
        // 递归读取所有文件
        function getFiels(dirname) {
            fs.readdir(dirname, { withFileType: true }, (err, files) => {
                for (let file of files) {
                    if (file.isDirectory()) {
                        const filename = path.resolve(dirname, file.name)
                        getFiles(filename)
                    } else {
                        console.log(file.name)
                    }
                }
            })
        }
        ```

    - **rename** ：Function

        > 重命名

        ```javascript
        fs.rename('旧'， '新')
        ```

---



### events

> 发出和监听事件

---

#### 常用方法

 - **on** : Fucntion

    > 监听、注册、发布

 - **off** ：Function

    > 注销

 - **emit** ：Function

    > 触发、订阅

- **eventNames** ：Function

    > 获取注册的所有事件

- **listenerCount** ：Function

    > 获取监听某个事件的个数

- **listeners** ：Function

    > 获取监听某个事件的回调函数

- **once** ：Function

    > 只监听一次

- **prependListener** ：Function

    > 提高监听优先

- **removeAllListeners** ：Function

    > 移除所有监听

**实例**

```javascript
const EventEmiter = require('events')

const bus = new EventEmiter()

// 监听
function clickHandle(args) {
    console.log(args)
}
bus.on('click', clickHandle)

// 发出
bus.emit('click', 'code')

// 注销
bus.off('click', clickHandle)
```

---



### URL

> 全局对象，替代 url

```javascript
const myUrl = new URL('https://www.baidu.com?id=12&name=10')
/**
URL {
  href: 'https://www.baidu.com/?id=12&name=10',
  origin: 'https://www.baidu.com',
  protocol: 'https:',
  username: '',
  password: '',
  host: 'www.baidu.com',
  hostname: 'www.baidu.com',
  port: '',
  pathname: '/',
  search: '?id=12&name=10',
  searchParams: URLSearchParams { 'id' => '12', 'name' => '10' },
  hash: ''
}
**/

// id=12&name=10
console.log(myUrl.search)

```



### URLSearchParams

> 全局对象，替代 querystring

```js
const myUrl = new URL('https://www.baidu.com?id=12&name=10')

// { 'id' => '12', 'name' => '10' }
const params = new URLSearchParams(myUrl.search)
params.get(id) // 12
```



### HTTP

#### 基本使用

```javascript
const http = require('http')

// 创建服务第一种方式
const server = http.createServer((req, res) => {
    res.end('Hello word')
})

// 创建服务第二种方式
const server = new http.Server((req, res) => {
    res.end('Hello word')
})

// 开启服务器
server.listen(8000, '0.0.0.0', () => {
    console.log('启动成功')
    // 获取端口号
    console.log(server.address().port)
})
```



---

 

#### 监听主机和端口号

- Server通过listen方法来开启服务器，并且在某一个主机和端口上监听网络请求：
  - 也就是当我们通过 ip:port的方式发送到我们监听的Web服务器上时；
  - 我们就可以对其进行相关的处理；
- listen函数有三个参数：
  - 端口port: 可以不传, 系统会默认分配端, 后续项目中 我们会写入到环境变量中；
  - 主机host: 通常可以传入localhost、ip地址127.0.0.1、或者ip地址0.0.0.0，默认是0.0.0.0；
    - localhost：本质上是一个域名，通常情况下会被解析成127.0.0.1；
    - 127.0.0.1：回环地址（Loop Back Address），表达的意思其实是我们主机自己发出去的包，直接被自己接收；
      - 正常的数据库包经常 应用层 - 传输层 - 网络层 - 数据链路层 - 物理层 ；
      - 而回环地址，是在网络层直接就被获取到了，是不会经常数据链路层和物理层的；
      - 比如我们监听 127.0.0.1时，在同一个网段下的主机中，通过ip地址是不能访问的；
    - 0.0.0.0：
      - 监听IPV4上所有的地址，再根据端口找到不同的应用程序；
      - 比如我们监听 0.0.0.0时，在同一个网段下的主机中，通过ip地址是可以访问的；
  - 回调函数：服务器启动成功时的回调函数；



---



#### request分析

> request：封装了客户端发给我们服务器的所有信息



##### 主要属性

- **url**

  > 请求路径
  >
  > http://127.0.0.1/user?name=cavan&age=19 -->  /user ?name=cavan&age=19

  ```javascript
  const http = require('http')
  
  // get http://127.0.0.1/user?name=cavan&age=19
  
  http.createServer((req, res) => {
      // /user?name=cavan&age=19
      console.log(req.url)
  })
  ```

  

- **method**

  > 请求方式 

  ```javascript
  const http = require('http')
  
  http.createServer((req, res) => {
      // GET
      console.log(req.method) 
  })
  ```

  

- **headers**

  > 请求头

  - **content-type**

    > 请求携带的数据类型

    - application/json表示是一个json类型；
    - text/plain表示是文本类型；
    - application/xml表示是xml类型；
    - multipart/form-data表示是上传文件；

  - **content-length**

    > 文件的大小和长度

  - **connection : " keep-alive "**

    -  http是基于TCP协议的，但是通常在进行一次请求和响应结束后会立刻中断；
    -  在http1.0中，如果想要继续保持连接：
       - 浏览器需要在请求头中添加 connection: keep-alive；
       - 服务器需要在响应头中添加 connection:keey-alive；
       - 当客户端再次放请求时，就会使用同一个连接，直接一方中断连接；
    -  在http1.1中，所有连接默认是 connection: keep-alive的；
       - 不同的Web服务器会有不同的保持 keep-alive的时间；
       - Node中默认是5s中；

  - **accept-encoding**

    > 告知服务器，客户端支持的文件压缩格式，比 如js文件可以使用gzip编码，对应 .gz文件；

  - **accept**

    > 告知服务器，客户端可接受文件的格式类型；

  - **user-agent**

    > 客户端相关的信息；



##### GET

```javascript
// postman -> POST JSON -> { "name": "cavan", "age": 19 }


const http = require('http')

// get http://127.0.0.1/user

http.createServer((req, res) => {
    if (req.url === '/user') {
        if (req.method === 'POST') {
            
            // 方式一
            req.on('data', (data) => {
                // req是Stream，所以data是Buffer
                const { name, age } = JSON.parse(data.toString())
            })
            
            // 方式二
            // 设置编码, data自动解码 
            req.setEncoding('utf-8')
            req.on('data', (data) => {
                const { name, age } = JSON.parse(data)
            })
        }
    }
})
```



##### POST

```javascript
// postman -> POST JSON -> { "name": "cavan", "age": 19 }


const http = require('http')

// get http://127.0.0.1/user

http.createServer((req, res) => {
    if (req.url === '/user') {
        if (req.method === 'POST') {
            
            // 方式一
            req.on('data', (data) => {
                // req是Stream，所以data是Buffer
                const { name, age } = JSON.parse(data.toString())
            })
            
            // 方式二
            // 设置编码, data自动解码 
            req.setEncoding('utf-8')
            req.on('data', (data) => {
                const { name, age } = JSON.parse(data)
            })
        }
    }
})
```



---



#### response分析

##### 响应

- **write**

  > 写出数据，但没有关闭流

- **end**

  > 写出数据并关闭流



##### HTTP响应码

![image-20210622173636820](C:\Users\MI\Desktop\我的笔记\img\image-20210622173636820.png)



##### 设置状态码

```javascript
const http = require('http')

http.createServer((req, res) => {
    
    // 方式一：直接复制
    res.statusCode = 400
    
    // 方式二： 
    res.writeHead(503)
})
```



##### 设置响应**header**

```javascript
const http = require('http')

http.createServer((req, res) => {
    
    // 方式一
    res.setHeader('Content-Type', 'text/plain;charset=utf8')
    
    // 方式二
    res.writeHead(200, {
       'Content-type': 'application/json;charset=utf8'  
    })
})
```



---



#### HTTP发送请求

> http也可以用于发送请求
>
> 就想浏览器中的axios
>
> axios支持浏览器和Node中使用
>
> 注意：回调函数中的res其实本质上是request，而不是response

- GET

  ```javascript
  // 服务器要先启动
  
  // 我们这里相当于客户端
  
  const http = require('http')
  
  http.get('http://localhot:8000', (res) => {
      res.on('data', (data) => {
          console.log(data.toString())
      })
  })
  ```

- POST

  ```javascript
  const http = require('http')
  
  http.request({
      method: 'POST',
      hostname: 'localhost',
      post: 8000
  }, (res) => {
      res.on('data', (data) => {
          console.log(data.toString())
      })
  })
  ```




#### 跨域

##### JSONP

*index.js*

```js
const http = require('http')

const server = http.createServer((req, res) => {

  const myUrl = new URL(req.url, 'http://localhost:8080')
  const cb = new URLSearchParams(myUrl.search).get('cb')
  switch (myUrl.pathname) {
    case '/user':
      res.write(`${cb}("abcefe")`);
      break;
    default:
      res.write('page not found')
  }
  res.end()
})

server.listen(8080, () => {
  console.log('服务开启')
})
```

*index.html*

```html
<script>
	function log(text) {
    console.log(text)
  } 
</script>
<script src="http://xxxxx.com/user?cb=log"></script>
```

##### CORS

```js
....

res.writeHeader(8080, {
  'content-type': 'application/json',
  'Access-Control-Allow-Origin': '*'
})

...
```



#### 实例：上传图片

```javascript
const http = require('http');
const fs = require('fs');
const qs = require('querystring');

const server = http.createServer((req, res) => {
  if (req.url === '/upload') {
    if (req.method === 'POST') {
      req.setEncoding('binary');

      let body = '';
      const totalBoundary = req.headers['content-type'].split(';')[1];
      const boundary = totalBoundary.split('=')[1];

      req.on('data', (data) => {
        body += data;
      });

      req.on('end', () => {
        console.log(body);
        // 处理body
        // 1.获取image/png的位置
        const payload = qs.parse(body, "\r\n", ": ");
        const type = payload["Content-Type"];

        // 2.开始在image/png的位置进行截取
        const typeIndex = body.indexOf(type);
        const typeLength = type.length;
        let imageData = body.substring(typeIndex + typeLength);

        // 3.将中间的两个空格去掉
        imageData = imageData.replace(/^\s\s*/, '');

        // 4.将最后的boundary去掉
        imageData = imageData.substring(0, imageData.indexOf(`--${boundary}--`));

        fs.writeFile('./foo.png', imageData, 'binary', (err) => {
          res.end("文件上传成功~");
        })
      })
    }
  }
});

server.listen(8000, () => {
  console.log("文件上传服务器开启成功~");
})

```



### url（废弃）

> 对url进行操作

---



#### 方法

- **parse**（废弃）

    > 解析url，并封装为对象

    ```javascript
    // http://127.0.0.1/user?name=cavan&age=19
    
    const url = require('url')
    url.parse('http://127.0.0.1/user?name=cavan&age=19')
    
    /**
    
    Url {
      protocol: 'http:',    
      slashes: true,        
      auth: null,
      host: '127.0.0.1',    
      port: null,
      hostname: '127.0.0.1',
      hash: null,
      search: '?name=cavan&age=19',
      query: 'name=cavan&age=19',
      pathname: '/user',
      path: '/user?name=cavan&age=19',
      href: 'http://127.0.0.1/user?name=cavan&age=19'
    }
    
    **/
    ```

- **format**

  > 格式化URL

  ```javascript
  const url = require('url')
  const urlObj = {
    href: 'https://www.baidu.com/?id=12&name=10',
    origin: 'https://www.baidu.com',
    protocol: 'https:',
    username: '',
    password: '',
    host: 'www.baidu.com',
    hostname: 'www.baidu.com',
    port: '',
    pathname: '/',
    search: '?id=12&name=10',
    searchParams: URLSearchParams { 'id' => '12', 'name' => '10' },
    hash: ''
  }
  
  url.format(urlObject)
  // https://www.baidu.com/?id=12&name=10
  ```

  

---



### querystring（废弃）

> 参数参数

---



#### 方法

- parse

    > 对符串进行解析 

    ```javascript
    const qs = require('querystring')
    qs.parese('name=cavan&age=19')
    
    // 第二参数、第三参数默认：&、=
    qs.parse('name=cavan&age=19', '&', '=')
    
    /**
    [Object: null prototype] { name: 'cavan', age: '19' }
    
    **/
    ```



---



## 脚手架

​	

#### 自定义终端命令

- npm init -y：初 始化

- 在index.js入口文件顶部添加

    > 用 node执行该文件

    ```javascript
    #!/usr/bin/env node
    ```

- 在package.json添加

    ```json
    "bin": {
    	"命令名": "入口文件"
    }
    ```

- npm link

    > 链接
    >
    > 断开：npm unlink

---



#### version

> 终端中通过命令行获取版本信息的设置

```javascript
// npm i commander

const program = require('commander')
// 获取package.json中的版本信息，并放入命令行中
parogram.version(require('./package.json').version)
// 解析
program.parse(process.argv)
```

---



#### options

> 设置命令行中的可选参数

```javascript
// npm i commander

const program = require('commander')

program.options('-d --dest <dest>', 'destination')

// 额外知识：监听
program.on('--help', function() => { ... })

// 解析
program.parse(process.argv)
```

---



#### 创建其他指令

```javascript
// npm i commander

const program = require('commander')

// 通常情况会将action的回调函数进行封装 -> action.js
program
	.command('create <project> [others...]')
	.description('xxxxxxx')
	.action((project, others) => { ... })

program.parse(process.argv)
```

---



#### create 指令

> 在program.xxx.xxx.action中的回调函数

- clone

    > 从github中下载模板
    >
    > **依赖第三方库库：download-git-repo**

    ```javascript
    // node install download-git-repo
    
    // 将函数转变为promise
    const { promisify } = require('util')
    
    // 导入并转变
    const download = promisify(require('download-git-repo'))
    
    // 下载，注意记得有async
    await download('direct: 地址', '项目名字', { clone: true })
    ```



- install、run、open

    > 自动安装package和运行
    >
    > **install、run ：另起一个进程处理数据**
    >
    > **open 依赖第三方库： open**
    >
    > ****

    ```javascript
    // 封装进程和运行终端命令
    // 起进程
    const { spawn } = require('child_process')
    const commandSpawn = (...args) => {
        new Promise((resolve, reject) => {
            // 返回进程对象
        	const childProcess = spawn(...args)
        	// 将进程打印的数据放入另一个进程的控制台显示
        	childProcess.stdout.pipe(process.stdout)
        	childProcess.stderr.pipe(process.pipe)
        	// 监听结束后
        	childProcess.on('close', () => {
            	resolve()
        	})
        })
    }
    module.exports = {
        commandSpawn
    }
    ```

    **install、run**

    ```javascript
    const { commandSpawn } = require('./xxxxx')
    
    // win默认使用npm.cmd，帮我们自动添加
    // mac、linux默认使用npm
    const command = process.platform === 'win32' ? 'npm.cmd' : 'npm'
    
    // install
    await commandSpawn(command, ['install'], { cwd: `./${project}` })
    
    // run
    // 因为一直没有close、所以会阻塞，因此不用await
    commandSpawn(command, ['run', 'serve'], { cwd: `./${project}` })
    
    // open
    // npm i open
    open('http://localhost:8080/')
    
    ```



---



## Buffer

> 计算机所有的内容都是用二进制来表示 
>
> 作用：处理二进制的数据
>
> 1byte = 8bit ：一个字节有8位
>
> Buffer相当于是一个字节数组，数组中的每一项是一个字节大小，显示时是十六进制
>
> utf-8：一个中文 = 3个字节 = 24位

---



### 方法

- **from**

    > 编码，默认utf-8

- **toString**

    > 解码，默认utf-8

- **alloc**

```javascript
// 编码
const buffer = Buffer.from("Hello")
const buffer2 = Buffer.from("Hello", 'utf16le')

// 解码
buffer.toString()
buffer2.toString('utf16le')

// 编码
const buffer3 = Buffer.alloc(8)  //8byte
buffer3[0] = ox88
```

---



### 注意点：

- **Buffer，默认申请一个*8 * 1024个字节内存**



---



## 事件循环和异步IO

> 事件循环 ：我们自己编写JavaScript和浏览器或者Node之间的桥梁



### 进程和线程 

> 进程（process）：计算机已经运行的程序
>
> 线程（thread）：操作系统能够运行运算调度的最小单位
>
> 进程是线程的容器

---



### 浏览器宏任务和微任务

> 优先执行所有微任务，再执行宏任务、执行完再看看当前宏任务是否有微任务，有则先执行微任务
>
> 简单说：有微任务先执行微任务

- 宏任务队列（macrotask queue）：**ajax、setTimeout、setInterval、DOM监听、UI Rendering**
- 微任务队列（microtask queue）：**Promise的then回调、 Mutation Observer API、queueMicrotask()**

---



### Node宏任务和微任务

	>  tick，不一定所有任务都在同一次tick中

- 宏任务（macrotask）：setTimeout、setInterval、IO事件、setImmediate、close事件；
- 微任务（microtask）：Promise的then回调、process.nextTick、queueMicrotask； 

---



### Node 任务队列

- 微任务队列：
    - next tick queue：process.nextTick；
    - other queue：Promise的then回调、queueMicrotask；
- 宏任务队列：
    - timer queue：setTimeout、setInterval；
    - poll queue：IO事件；
    - check queue：setImmediate；
    - close  queue：close事件；
- 注意setTimeout、setInterval中的回调函数，放入红黑树队列有延迟



---





## Stream



### Readable

> 读取文件的具体内容

```javascript
const fs = require('fs')
const reader = fs.createReadStream('./foo.txt', {
    start: 2,
    end: 9,
    highWaterMark: 4 // 每次读取4个
})


// 监听数据读取
reader.on('data', (data) => {
    console.log(data)
    
    // 读取暂停
    reader.pause()
    // 两秒后继续读取
    setTimerout(() => {
        reader.resume()
    })
})

// 监听文件打开
reader.on('open', (data) => { ... })

// 监听文件读取结束
reader.on('end', (data) => { ... })

// 监听文件关闭
reader.on('close', (data) => { ... })
```

---



### Writable

> 写入文件
>
> start：3，会在第三个字节中替换指定内容
>
> 记得关闭

```javascript
const fs = require('fs')
const writer = fs.createWriteStream('./foo.txt', {
    flags: 'a+'
    start: 3
})

// 写入
writer.write('hello', (err) => { ... })

// 关闭
writer.close()
                                
// 关闭并写入
writer.end('结束啦')                                
                  
```

---



### pipe 

```javascript
// 复制文件所有内容
const fs = require('fs')
fs.createReadStream('./foo.txt').pipe(fs.createWriteStream('./foz.txt'))
```



---





---



## Express

> Express是一个路由和中间件的Web框架，它本身功能非常少
>
> Express整个框架的核心就是中间件，理解了中间件其他一切非常简单
>
> 本质上是一系列中间件函数的调用

---





### 安装

- 通过express提供的脚手架，直接创建一个应用的骨架
    - npm install express-generator -g
    - express 项目文件名
    - npm install
- 从零搭建自己的express应用结构

---




### 基本使用

```javascript
const express = require('express')

const app = express()

// 监听路径
app.get('/', (req, res, next) => {
    ....
})

app.post('/', (req, res, next) => {
    ...
})

// 开启监听
app.listen(8000, () => {
    console.log('服务器开启成功')
})
```

---



### 中间件

> 本质上是传递给express的一个回调函数
>
> 回调函数接收三个参数：
>
> 	- 请求对象（request对象）
> 	- 响应对象（response对象）
> 	- next函数（在express中定义的用于执行下一个中间件的函数）
>
> 如果当前中间件功能没有结束请求-响应周期，则必须调用next()将控制权传递给下一个中间件功能，否则，请求 将被挂起。



#### 作用

- 执行任何代码；
- 更改请求（request）和响 应（response）对象；
- 结束请求-响应周期（返回数据）；
- 调用栈中的下一个中间件； 



#### 使用

```javascript
const express = require('express')
const app = express()

// 普通中间件
app.use((req, res, next) => {
    console.log('全匹配中间件')
    next() // 可以执行下一个中间件
})

// 路径中间件
app.user('/home', (req, res, next) => {
    console.log('只配置/home的路径，并且对methods没有要求')
})

// 路径方法中间件
app.get('/home', (req, res, next) => {
    console.log('只配置GET方式的/home路径')
})

// 连接注册中间件
app.get('home', (req, res, next) => {
    console.log("middleware 01")
    next()
}, (req, res, next) => {
    console.log('middleware 02')
})

// 开启监听 
app.listen(8000, () => {
    console.log('启动中间件')
})
```

---



### 参数解析

#### POST、PUT、PATCH

- **json**

    > express.json
    >
    > 内置
    >
    > 解析POST，content-type = 'application/json'

    ```javascript
    const express = require('express')
    
    const app = express()
    
    app.use(express.json())
    ```

- **urlencoded**

    > express.urlencoded
    >
    > 内置
    >
    > 解析POST，content-type = 'aplication/x-www-form-urlencoded'
    > extended： 解析urlencoded是否使用第三方库

    ```javascript
    const express = require('express')
    
    const app = express()
    
    app.use(express.urlencodeed({extended: true}))
    ```

- **form-data**

    > multer
    >
    > 第三方
    >
    > 解析POST，content-type = 'application/form-data'
    >
    > uplaod.any() 不要全局使用，有问题

    ```javascript
    const express = require('express')
    
    const app = express()
    
    const multer = require('multer')
    const upload = multer()
    
    app.post('/user', upload.any(), (req, res, next) => { 
    	console.log(req.body)
    })
    ```

- 特殊：**morgan**

    > 第三方
    >
    > 打印日志

    ```javascript
    const express = require('express')
    const fs = require('fs')
    
    const morgan = require('morgan')
    
    const app = express()
    
    const loggerWriter = fs.createWriteStream('./logs/access.log', { flags: 'a+' })
    
    app.use(morgan('combined', { stream: loggerWriter }))
    
    ```

    

#### GET

- **params**

    > http://localhost:8000/user/123/li

    ```javascript
    app.get('/user/:id/:name', (req, res, next) => {
        console.log(req.params)  // { id: '123', name:'li' }
    })
    ```

- **query**

    > http://localhost:8000/user?id=123&name=li

    ```javascript
    app.get('/user', (req, res, next) => {
        console.log(req.query)  // { id: '123', name:'li' }
    })
    ```

    

---

### 处理响应

> 响应

```javascript
app.get('/login', (req, res, next) => {
    
    // 返回json方式一
    res.type('application/json')
    res.end({ xxxx })
    
    // 返回json方式二
    res.json({ name: 'li' })
    res.json([ 1, 2, 4 ])
    
    // 返回状态
    res.status(204)
    
})

```



---

### 实例：图片上传

```javascript
const express = require('express')
const path = require('path')

const multer = require('multer')

const app = express()

// 设置图片上传位置和图片名字
const storage = multer.diskStorage({
  destination: function (req, file, cb) {
    cb(null, '/my-uploads')
  },
  filename: function (req, file, cb) {
    cb(null, file.fieldname + '-' + Date.now() + path.extname(file.originalname))
  }
})

const upload = multer({ storage })

app.post('/upload', upload.array('file'), (req, res, next) => {
    // 获取name = 'file'的图片数组
    console.log(res.files)
    res.end('结束')
})


app.listen(8000, () => console.log('开启成功'))
```

---



### 路由

> 一个Router实例拥有完整的中间件和路由系统



#### 基本使用

**./routers/users.js**

```javascript
const express = require('express')

const router = express.Router()

router.get('/', (req, res, next) => {})

router.get('/:id', (req, res, next) => {})

router.post('/', (req, res, next) => {})

module.exports = router
```

**./index.js**

```javascript
const express = require('express')
const usersRouter = require('./routers/users')

const app = express()

app.use('/users', usesrRouter)

app.listen(8000, () => {})
```

---



### 静态服务器部署

```javascript
const express = require('express')

const app = express()

app.use(express.static('./build'))

app.listen(8000, () => {})
```

---



### 错误处理

```javascript
const express = require('express')

const app = express()

app.post('/login', (req, res, next) => {
    if (isLogin) {
        ...
    } else {
        next(new Error('xxx'))
    }
})

app.use((err, req, res, next) => {
    let status = 400
    let message = ''
    switch(err.message) {
        case xxxx:
            message = '....'
        default:
            message = '...'
    }
    res.status(status)
    res.json({
        errCode: status,
        errMessage: message
    })
})


app.listen(8000, () => {})
```



---



## Koa

> 更强大的异步处理能力
>
> koa对context的request、response做了代理



### 基本使用

```javascript
const Koa = require('koa')

const app = new Koa()

app.use((context, dsipatch) => {
    // context.request
    // context.response
    // dispatch()
    
    // end
    context.response.body = 'xxx'  // json、array、object、buffer、string
})

app.listen(8080, () => { ... })
```

---



### 注册中间件

- 注册中间件只能通过use方法
- 没有提供methods的方式来注册中间件
- 没有提供path中间件来匹配路径 
- 没有提供连续注册中间件

---



### 路由

> koa没有内置router
>
> 第三方router：koa-router
>
> 因为是第三方的所以方法更像express 



**/router/users.js**

```javascript
const Router = require('koa-router')

const router = new Router({prefix: '/users'})

router.put('/', (ctx, next) => {
    ctx.response.body = 'xxx'
})

module.exports = router
```

**index.js**

```javascript 
const Koa = require('Koa')

const userRouter = require('./router/users')

const app = new Koa()

app.use(userRouter.routes())

// 路由中没有的method也可以访问，返回：
// Not Implemented （501）：put、delete/patch
// Method Not Allowed（405）：link、copy、lock
app.use(userRouter.allowedMthods())

app.listen(8000, () => {})
```

---



#### 参数解析

##### GET

> query、params

```javascript
// 路由中
const Router = require('koa-router')
const router = new Router({ prefix: '/user' })

// http:localhost/user/123?name=li
router.get('/:id', (ctx, next) => {
    console.log(ctx.request.params)  // { id: '123' }
    console.log(ctx.request.query)  // { name: 'li' }
})
```

##### POST、PUT、PATCH

- **json、urlencoded**

    > 第三方：koa-bodyparser

    ```javascript
    const Koa = require('koa')
    
    const bodyParser = require('body-parser')
    
    const app = new Koa()
    
    ----------------
    app.use(bodyParser())
    
    app.use((ctx, next) => {
        console.log(ctx.request.body)
    })
    ----------------
    
    app.listen(8999, () => {})
    ```

- **form-data**

    > 第三方：koa-multer
    >
    > 最好路由中使用、不要全局使用
    >
    > multer -> ctx.req

    ```javascript
    // 路由中
    const Router = require('koa-router')
    const router = new Router({ prefix: '/user' })
    
    const multer = require('multer')
    
    ---------------------
    const upload = multer()
    
    app.post('/', upload.any(), (ctx, next) => {
        console.log(ctx.req.body)
    })
    --------------------
    ```

---



### 处理响应

- **ctx.response.body**

    > 支持的输出
    > -  string ：字符串数据
    > - Buffer ：Buffer数据
    > - Stream ：流数据
    > - Object|| Array：对象或者数组
    > - null ：不输出任何内容
    > - 如果response.status尚未设置，Koa会自动将状态设置为200或204

---



### 静态服务器

- npm install koa-static

- ```javascript
    const Koa = require('koa')
    const koaStatic = require('koa-static')
    
    const app = new Koa()
    app.use(koaStatic('./build'))
    
    ....
    ```

---



### 错误处理

```javascript
const Koa = require('koa')

const app = new Koa()

app.use((ctx, next) => {
    if(xxx) {
        ctx.app.emit('error', new Error('xxxxx'), ctx)
    }
})

app.on('error', (err, ctx) => {
    ctx.status = 401
    ctx.body = 'xxx'
})

...
```



---



## MYSQL



#### DDL

> Data Definition Language ：数据定义语言
>
> 对数据库或者表进行：创建、删除、修改等操作

- 查看所有数据库

    ```mysql
    SHOW DATABASES;
    ```

- 使用某一个数据库

    ```mysql
    USE `database_name`;
    ```

- 查看当前正在使用的数据库

    ```mysql
    SELECT DATABASE();
    ```

- 创建数据库

    ```mysql
    CREATE DATABASE `database_name`;
    
    CREATE DATABASE IF NOT EXISTS `database_name`;
    
    CREATE DATABASE IF NOT EXISTS `database_name` DEFAULT CHARACTER SET utf8mb4 COLLATE utf8mb4_0900_ai_ci;
    ```

-  删除数据库

    ```mysql
    DROP DATABASE `database_name`;
    DROP DATABASE IF EXISTS `database_name`;
    ```

- 修改数据库的字符集和排序规则

    > 排序规则：
    >
    > ​	- ai：不区分清浊音，as：区分清浊音
    >
    > ​	- ci：不区分大小写，cs：区分大小写

    ```mysql
    ALTER DATABASE `database_name` CHARACTER SET = utf8 COLLATE = utf8_unicode_ci;
    ```

- 查看所有表

    ```mysql
    SHOW TABLES;
    ```

- 查看某一个表的结构

    ```mysql
    DESC `table_name`;
    ```

- 查看表的创建sql语句

    ```mysql
    SHOW CREATE TABLE `table_name`;
    ```

- 创建表

    ```mysql
    CREATE TABLE `table_name`(
    	username varchar(20),
        age int
    );
    
    CREATE TABLE IF NOT EXISTS `table_name` (
     .....
    );
    ```

- 删除表

    ```mysql
    DROP TABLE `table_name`;
    
    DROP TABLE IF EXISTS `table_name`;
    ```

---



#### DML

> Data Manipulation Language ：数据操作语言
>
> 对表的进行：添加、删除、修改等操作



- 修改表名

    ```mysql
    ALTER TABLE `table_name` RENAME TO `new_table_name`;
    ```

- 添加一个新的列

    ```mysql
    ALTER TABLE `table_name` ADD `col_name` 类型;
    ```

- 修改字段名

    ```mysql
    ALTER TABLE `table_name` CHANGE `old_field_name` `new_field_name` 类型;
    ```

- 修改字段类型

    ```mysql
    ALTER TABLE `table_name` MODIFY `field_name` 类型;
    ```

- 删除某一字段

    ```mysql
    ALTER TABLE `table_name` DROP `field_name`;
    ```

- 根据一张表结构创建另一张表

    ```mysql
    CREATE TABLE `new_talbe_name` LIKE `new_table_name`;
    ```

- 根据另外一张表的所有内容，创建一个新的表，不包括表结构 

    ```mysql
    CREATE TABLE `new_table_name` (SELECT * FROM `table_name`)：
    ```

    

---



- 插入数据

    ```mysql
    INSERT INTO `table_name` VALUES (field1_value, field2_value);
    
    INSERT INTO `table_name` (field1, field2) VALUES (field1_value, field2_value);
    ```

- 删除数据

    ```mysql
    # 删除所有数据
    DELETE FROM `table_name`;
    
    # 删除符合条件的数据
    DELETE FROM `table_name` WHERE `field` = field_value;
    ```

- 更新数据

    ```mysql
    UPDATE `table_name` SET `field1` = field1_value, `field2` = field2_value
    						where `field3` = field3_name;
    ```

---



#### DQL  ( 重点 )

> Data Query Language ：数据查询语言
>
> 从数据库中查询记录



**格式**

```mysql
SELECT select_expr [, select_expr]...
	[FROM table_references]
	[WHERE where_condition]
	[ORDER BY expr [ASC | DESC]]
	[LIMIT {[offset,] row_count | row_count OFFSET offset}]
	[GROUP BY expr]
	[HAVING where_condition]
```



- 查询所有

    ```mysql
    SELECT * FROM `table_name`;
    ```

- 查询指定字段

    ```mysql
    SELECT field1, field2 FROM `table_name`;
    ```

- 对字段结果起别名

    ```mysql
    SELECT field1 as new_field1 FROM `table_name`;
    ```

- **WHERE**

    - 比较运算符

        > <，>，=，!=，>=，<=

    - 逻辑运算

        > AND，OR，&&，||
        >
        > BERWEEN  ...  AND ...  （包含等于）
        >
        > IS  NULL，IS  NOT  NULL

    - 模糊查询

        > LIKE
        >
        > **%** 表示匹配任意个的任意字符
        > **_** 表示匹配一个的任意字符

        ```mysql
        SELECT * FROM `talbe_name` WHERE `field` LIKE '%_xxx';
        ```

    - IN

        > 取其中一个值

        ```mysql
        SELECT * FROM `talbe_name` WHERE `field` IN ('XXX', 'XXX');
        ```

- **ORDER BY**

    > 结果排序
    >
    > ASC：升序
    >
    > DESC：降序

    ```mysql
    SELECT * FROM `talbe_name` ORDER BY `field1` ASC, `field2` DESC;
    ```

- **LIMIT**

    > 分页

    ```mysql
    # 查询从第十条开始的，二十条
    SELECT * FROM `talbe_name` LIMIT 20 OFFSET 10;
    
    SELECT * FROM `talbe_name` LIMIT 20, 0;
    ```

- **聚合函数**

    > 表示对值集合（组）进行操作的函数
    >
    > 如果没有GROUP BY，那么将所有数据看成一组：SELECT  ...  FROM 中不允许非聚合函数

    - SUM

        > 总和

        ```mysql
        SELECT SUM(field) FORM `table_name`
        
        // 起别名
        SELECT SUM(field) new_field_name FORM `table_name`
        ```

    - AVG

        > 平均数

    - MAX

    - MIN

    - COUNT

        > 个数
        >
        > *：数据总数
        >
        > field：field字段的总数，不包括NULL
        >
        > DISTINCT：去重

        ```mysql
        SELECT COUNT(*) FORM `table_name`
        
        # 去重
        SELECT COUNT(DISTINCT `field`) FORM `table_name`
        ```

- GROUP BY

    > 分组
    >
    > SELECT ... FROM，只能放聚合函数或值相等的字段

    ```mysql
    SELECT `field`, AVG(`field`) FROM `table_name` GROUP BY `field`
    ```

- HAVING

    > 对分组后的数据进行筛选

    ```mysql
    SELECT `field`, AVG(`field`) `avgField` FROM `table_name` GROUP BY `field` 
    											HAVING `avgField` > xxx;
    ```

    



#### DCL

> Data Control Language：数据控制语言
>
> 对数据库、表格的权限进行相关访问控制操作

---



#### 表约束

- **主键：PRIMARY KEY**
    - 唯一不可重复不为空
    - 是表中唯一的索引
- **唯一：UNIQUE**
  
-  不可重复，NULL可以
  
- **不能为空：NOT  NULL**

- **默认值：DEFAULT**

    ```mysql
    // 默认根据当前时间
    ALTER TABLE `talbe_name` MODIAY `field_name` 类型 DEFAULT CURRENT_TIMESTAMP;
    // 默认根据更新时的时间
    ALTER TABLE `talbe_name` MODIAY `field_name` 类型 DEFAULT CURRENT_TIMESTAMP
    													ON UPDATE CURRENT_TIMESTAMP;
    ```

    

- **自动递增：AUTO_INCREMENT**

- **外键：FOREIGN KEY**

    ```mysql
    # 创建表时
    CREATE TABLE `field` (
    	xxxxx,
        FOREIGN KEY (`field_name`) REFERENCES `other_table_name`(`other_field_name`)
    );
    
    # 已经有表并且有字段
    # 先添加字段
    ALTER TABLE `table_name` ADD `field_name` 类型;
    # 再添加外键
    ALTER TABLE `table_name` ADD FOREIGN KEY (`field_name`) REFERENCES 			`other_talbe_name`(`other_field_name`);
    ```

    - action：更新或删除

        - RESTRICT（默认属性）：当更新或删除某个记录时，会检查该记录是否有关联的外键记录，有的话会报错的，不允许更新或删除；
        - NO ACTION：和RESTRICT是一致的，是在SQL标准中定义的；
        - CASCADE：当更新或删除某个记录时，会检查该记录是否有关联的外键记录，有的话：
            - 更新：那么会更新对应的记录；
            - 删除：那么关联的记录会被一起删除掉；
        - SET NULL：当更新或删除某个记录时，会检查该记录是否有关联的外键记录，有的话，将对应的值设置为NULL

        ```mysql
        # 设置
        # 获取外键名
        SHOW CREATE TABLE `table_name`;
        # 删除外键
        ALTER TABLE `products` DROP FOREIGN KEY `foreign_key_name`;
        # 添加外键
        ALTER TABLE `products` ADD FOREIGN KEY (brand_id) REFERENCES brand(id)
        													ON UPDATE CASCADE
        													ON DELETE RESTRICT;
        ```

---



#### 多表查询

- SQL  JOIN

    - 左连接

        > LEFT  JOIN  ：LEFT  OUTER  JOIN
        >
        > 左边的表全部显示

        ```mysql
        SELECT * FROM `table1_name` LEFT JOIN `table2_name` ON `table1_name`.field = `table2_name`.field;
        ```

    - 右连接

        > RIGHT  JOIN  :  RIGHT  OUTER  JOIN

    - 内连接

        > INNER  JOIN  :  CORSS  JOSIN  :  JOIN

    - 全连接

        > MySQL没有FULL  JOIN，但我我们可以用UNION实现连接效果
        >
        > UNION 

        ```mysql
        (SELECT .....)
        UNION
        (SELECT ....)
        ```

        

<img src="https://s2.loli.net/2022/03/02/hXWosckzjxRPw4N.png" alt="image-20210624171820103" style="zoom:67%;" />

 	#### 对象和数组

- 将数据转成对象（一对多）

    ```mysql
    SELECT ..., JSON.BOJECT(new_field1, field1, new_fiedl2, field2) FROM ...
    ```

- 将多条数据转成对象数组 （多对多）

    ```mysql
    SELECT ...., JSON_ARRAYGG(JASON.OBJECT(.....)) FROM ... GROUP BY ...
    ```

    

---



## 使用SQL



### 基本使用

> 第三方库驱动：mysql2

```javascript
const mysql = require('mysql2')
const connection = mysql.createConnection({
    host: 'localhost',
    port: 3306,
    database: 'bili',
    user: 'root',
    password: 'abc123'
})

const statement = `
	SELECT * FROM products WHERE price > 3000;
`
connection.query(statement, (err, results, fields) => {
    ...
    // 结束
    connection.end()
    // 强制结束，不抛出错误
    connection.destory()
})

connection.on('error', () => {})
```

---



### 预处理：Prepared

> 性能好，防止sql注入
>
> 如果再次执行该语句，它将会从LRU（Least Recently Used） Cache中获取获取，省略了编译statement的时间来提高性能

```javascript
const mysql = require('mysql2')
const connection = mysql.createConnection({
    host: 'localhost',
    port: 3306,
    database: 'bili',
    user: 'root',
    password: 'abc123'
})

const statement = `
	SELECT * FROM products WHERE price > ?;
`
connection.execute(statement, ['3000'], (err, results) => {
    ...
})
```

---



### 连接池：Connection Pools

> 问题：同时多个请求，我们创建的连接可能被占用。并且每次需要再创建，性能不好
>
> 连接池可以在需要的时候自动创建连接，并且创建的连接不会被销毁，会放到连接池中，后续可以继续使用

```javascript
const mydql = require('mysql2')

const connections = mysql.createPool({
    host: 'localhost',
    port: 3306,
    database: 'bili',
    user: 'root',
    password: 'abc123',
    // 最多创建多少连接池，并非一次性全部创建，根据请求创建
    connectionLimit: 10,
})

const statement = `
	SELECT * FROM products Where score = ? and price > ?;
`

connections.execute(statement, [10, 3000], (err, result) => { ... })

// Promise
connections.promise().execute(statement, [10]).then(([results, field]) => { ... }).catch()
```

---



### Sequelize

> 对象关系映射：Oject Relational Mapping：ORM
>
> 第三方库：sequelize

```
开发方式一：
	程序中编写sql语句
开发方式二：
	不需要编写sql语句，操作一个类（定义）方法
```



#### 基本使用

```javascript
const { Sequelize } = require('sequelize')
const sequelize = new Sequelize('bili', 'root', 'abc123', {
    host: 'localhost',
    dialect: 'mysql'
})
sequelize.authenticate().then().catch()
```



#### 单表操作

```javascript
const { Sequelize, DataTypes, Model, Op }  = require('sequelize')
const sequelize = new Sequelize('bili', 'root', 'abc123', {
    host: 'localhost',
    dialect: 'mysql'
})


// 定义类
class Product extends Model {}
Product.init({
    id: {
        type: DataTypes:INTEGER,
        primaryKey: true,
        autoIncrement; true
    },
    title: {
        type: DataTypes.STRING,
        allowNotNull: false
    },
    price: {
        type: DataTypes.DOUBLE,
        allowNull: faslse,
    },
    score: DataTypes.DOUBLE
}, {
    tableName: 'products',
    createAt: false,
    updaeAt: false,
    sequelize
})

//定义方法
async function queryProducts() {
    
    // 查询所有
    const result = await Product.findAll()
    
    // 根据条件查询
    const result = await Product.findAll({
        where: {
            price: {
                [Op.gte]: 5000
            }
        }
    })
    
    // 插入
    const result = await Product.create({
        title: '',
        price: 1000,
        score: 9.9
    })
    
    // 更新
    const result = await Product.create({
        price: 8000
    }, {
        where: {
            id: 1
        }
    })
}

queryProducts()
```



#### 一对多

```javascript
const { Sequelize, DataTypes, Model } = require('sequelize')

const sequelize = new Sequelize('bili', 'root', 'abc123', {
    host: 'localhost',
    dialect: 'mysql'
})


class Brand extend Model {}
Brand.init({})


class Product extends Model {}
Product.init({
    id: {
        type: DataTypes.INTEGER,
        primaryKey: true,
        autoIncrement: true,
    },
    title: {
        type: DataTypes.STRING,
        allowNUll: fasle
    },
    brandId: {
        field: 'brand_id',
        type: DataTypes.INTEGER,
        references: {
            model: Brand,
            key: 'id'
        }
    }
    ...
}, {
    createAt: false,
    updateAt: false,
    squelize
})



// 将表联系在一起
Product.belongsTo(Brand, {
    foreignKey: 'brandId'
})


async function queryProducts() {
    const result = Product.findAll({
        // 联合查询
        include: {
            model: Brand
        }
    })
}

```



#### 多对多

```javascript
const { Sequelize, DataTypes, Model } = require('sequelize')

const sequelize = new Sequelize('bili', 'root', 'abc123', {
    host: 'localhost',
    dialect: 'mysql'
})


class Student extend Model {}
Brand.init({})


class Course extends Model {}
Product.init({})

class StudentCourse extends Model {}
StudentCourse.init({
    id: { ... },
    studentId: {
        type: DataTypes.INTEGER,
        field: 'student_id',
        referencts: {
            model: 'Stuent',
            key: 'id'
        }
    },
    courseId: {
        type: DataTypes.INTEGER,
        field: 'course_id',
        referencts: {
            model: 'Course',
            key: 'id'
        }
    },
})
    

// 关系
Student.belongsToMany(Course, {
    through:StudnetCourse,
    foreignKey: 'studnetId',
    otherKey: 'courseId'
})    
Course.belongsToMany(Student, {
    through:StudentCourse,
    foreignKey: 'courseId',
    otherKey: 'studentId'
})


// 查询
const result = Student.findAll({
    include: {
        model: Course
    }
})
```







