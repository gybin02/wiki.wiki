1. PostMan发起请求： 获得result
2. 数据整理
```
var result= ...;

//数据整理

for(var i=0;i<result.data.length;i++){
	var item= result.data[i];
	item.radio=(item.PB/item.PETTM)*100;
	item.PB=parseFloat(item.PB);
	item.PETTM=parseFloat(item.PETTM);
	item.PETTM50Percentile= parseFloat(item.PETTM50Percentile);
	item.PB50Percentile=parseFloat(item.PB50Percentile);
}
```

3. 数据显示

```
	console.table(result.data,["SecuAbbr","PETTM","PB","radio","PETTM50Percentile","PB50Percentile"])

```
