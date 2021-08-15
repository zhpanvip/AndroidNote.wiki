## Tinker实现原理

![](https://upload-images.jianshu.io/upload_images/4758234-ee5027bfe92f6515.png?imageMogr2/auto-orient/strip|imageView2/2/w/669/format/webp)

如上图，BaseApk就是我们的基准包，也就是渠道上线的包。NewApk就是我们的hotfix包，包括修复的代码资源以及so文件。

Tinker做了对应的DexDiff、ResDiff、BsDiff来产出一个patch.apk,里面具体内容也是由lib、res和dex文件组成，assets中还有对应的dex、res和so信息

![](https://upload-images.jianshu.io/upload_images/4758234-9e2b054d0907c188.png?imageMogr2/auto-orient/strip|imageView2/2/w/431/format/webp)

然后Tinker通过找到基准包data/app/packagename/base.apk通过DexPatch合成新的dex，并且合成一个tinker_classN.apk(其实就是包含了所有合成dex的zip包)接着在运行时通过反射把这个合成dex文件插入到PathClassLoader中的dexElements数组的前面，保证类加载时优先加载补丁dex中的class。



链接：https://www.jianshu.com/p/3c2d19e20543
