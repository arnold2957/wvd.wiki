现在, 你可以修改位于"\resources\quest\quest.json"的json文件, 来进行自定义的副本刷取行为!  

结构体的标准如下:  
```
"lounge":{  
        "_TYPE":"dungeon",  
        "questName":"[宝箱]水路船二lounge",  
        "_TARGETINFOLIST":[  
            ["stair_lounge","左上",[292,394]],  
            ["chest","左上", \[ \[0,0,900,739],\[0,529,212,106]]],  
            ["stair_shiphold","左上",[292,394]],  
            ["harken",null,null]  
        ],  
        "_EOT":[  
            ["press","TradeWaterway",["EdgeOfTown",[1,1]],1],  
            ["press","shiphold",[1,1],1]  
        ]  
    },  
```