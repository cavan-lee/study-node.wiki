# NPM

> npm：Node Package Manager
>
> 存放到：registry



## 项目配置文件

> package.json
>

### 常见属性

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

### 脚本

#### JS文件中读取package.json中的值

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

#### 通过scripts读取值

*package.json*

```json
"scripts": {
  "linux-mac": 'echo $npm_package_version',
  "window": "echo %npm_package_version%"
}
```



### cross-env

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



## npm 命令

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

  

## npx 命令

> 使用当前项目的库，如果没有这使用网络上的，但并不安装到本地

```shell
npx create-react-app my-react --template
```



---



## npm install 过程	

![image-20210620011030933](https://s2.loli.net/2022/02/24/9zVFhAuB2sTo3Ey.png)



## Yarn

![image-20210620013932847](C:\Users\MI\Desktop\我的笔记\img\image-20210620013932847.png)

---

## 版本规范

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