#### 项目地址
[easy-pack](https://github.com/onvno/easy-pack)

#### 项目演示
![](http://ww1.sinaimg.cn/large/63885f75ly1frh6f0fpmfg20g80mqguf.gif)

#### 初衷

项目中都会用到webpack,但每个项目的重复配置太多，还经常会因为某个版本升级，导致原先的配置失效，重新花时间去整理。
遂想把webpack配置模块化，简单化，可视化。

EasyPack只专注在构建方面，目前基于webpack3构建开发

- 效率：避免重复配置的工作
- 交互便捷：实现可视化操作
- 人性化：直接暴露配置，方便修改
- 专注开发


#### 关于脚手架

默认约定src作为开发目录，dist为build构建目录，dev为dll开发阶段预编译存放目录。
目前src目录下只提供基本的测试demo，不提供完整的脚手架服务，原因有二：

- 每个FE心中都有一套自己认为合理舒服的目录结构
- 个人精力有限

#### 配置说明

- 支持es6/react/vue
- 支持less/scss/postcss
- 支持热更新
- 支持DLL预编译，cacheloader优化
- 支持proxy&mock数据

#### 其他

- todo: 如果反响不错，后续会增加webpack4 & 上线AppStore
- 感谢uba的mock和proxy配置
- 个人精力有限，难免测试不完整，希望伙伴提出问题&一同解决