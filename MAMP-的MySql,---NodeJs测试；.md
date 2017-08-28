1. MAMP的SQL密码是： Root，root;

```javascript
var mysql = require("mysql");
var connection = mysql.createConnection({
//或者 localhost。
    host:"127.0.0.1",
    user:'root',
    password:'root',
    database:'test'
});

connection.connect();

connection.query('select * from post limit 10',function (err, rows, fields) {
    if(err){
        throw err;
    }
    console.log(fields);
    console.log(rows);
});

connection.end();
```

3. MAMP Pro 其中的MySql 必须要开启： allow Network access to Mysql;
4. 改完要重启；