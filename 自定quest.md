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