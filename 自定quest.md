现在, 你可以修改位于"\resources\quest\quest.json"的json文件, 来进行自定义的副本刷取行为!  

结构体示例如下:  
```
"fortress-B3F":{
        "_TYPE":"dungeon",
        "questName":"[宝箱]要塞三层",
        "_TARGETINFOLIST":[
            ["chest",[[100,1200,700,100]],[[0,355,480,805],[320,1053,300,200]]],
            ["harken2",[[100,1200,700,100]],null]
        ],
        "_EOT":[
            ["press","impregnableFortress",["EdgeOfTown",[1,1]],1],
            ["press","fortressb3f","input swipe 650 250 650 900",1]
        ]
    },
```

### 首先，先给这个任务起名字。  
这个任务需要两个名字，一个是内部代号，对应上文的`fortress-B3F`。这个代号要和其他的任务代号不同。另一个是用于展示的文本，对应上文的 `"questName":"[宝箱]要塞三层"`。这个文本也是为了未来的本地化——想象一下每个任务在不同语言下有不同的展示文本，但是具有同一个内部代号！  

### 接着是_EOT部分。  
EOT，edge of town，是游戏内从主城到副本的必经环节。回忆一下你是如何进入副本的：点击EOT，点击某个区域，然后点击某个楼层，然后进入副本。_EOT就是模拟这一串点击。  
Wvdas的特色之一，[FindcoordsOrElseExecuteFallbackAndWait](https://github.com/arnold2957/wvd/wiki/%E6%A0%B8%E5%BF%83%E5%87%BD%E6%95%B0%E4%BB%A5%E5%8F%8A%E7%94%A8%E6%B3%95#findcoordsorelseexecutefallbackandwait)，独一无二的“确保点击一定是真的点击了”的函数。该函数的三个参数，目标`target`，回滚操作`fallback`，等待`wait`，就对应了_EOT的元素列表中的元素。  
比如，例子中的`["press","impregnableFortress",["EdgeOfTown",[1,1]],1]`，等同于执行`Press(FindcoordsOrElseExecuteFallbackAndWait("impregnableFortress",["EdgeOfTown",[1,1]],1))`。  

### 最后, 设置路径点.
我们将在打开的地图中搜索一个路径点. 一个路径点是由三个要素构成的: 目标, 搜索方向, 搜索区域.  
- 目标  
目标支持常规目标, 也支持自定义图片.   
常规目标包括`'harken'`,`'chest'`,`'leaveDung'`,`'position'`,   其中`'harken'`,`'chest'`,`'leaveDung'`就对应地图上的哈肯,宝箱和退出地下城. 而`'position'`是一个自定义坐标. 如何使用这个坐标, 请参阅本小结的末尾"搜索区域"部分.
自定义图片时, 将图片放入`"_internal\resources\images"`, 并填写不含后缀的文件名即可.  

