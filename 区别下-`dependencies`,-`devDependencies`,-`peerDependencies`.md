# dependencies
项目使用时候的依赖声明，比如你的库依赖了某个小工具，库提供给别人就应该包含的。放在这个里面

## devDependencies
开发依赖，你开发这个库的时候依赖的工具。一般是运行环境，编译工具。**有个特别的**，就是如果你想抽取你的依赖到 `peerDependencies` 中，那么开发过程，请将你的依赖，比如 `vue/react` 放入 `devDependencies` 并且在 `webpack` 打包工具中，build 的时候设置 externals, 排除这些依赖库，减少你自身库的大小。

## peerDependencies
项目的依赖，特别是你的库是一个插件形式的时候，你最好将你的主依赖在构建的时候排除掉，不然用户代码体积会变大。


