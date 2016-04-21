Welcome to the yeru130.github.io wiki!

var str="<title>项目目录</title>";
var reg=/^(?:\<title\>)(.*)(?:\<\/title\>)$/;
reg.exec(str);
["<title>项目目录</title>", "项目目录"]
正则表达式之分组捕获，分组捕获要用reg.exec(str); 分组捕获首先会显示你捕获的这个字符串，第二个捕获才是分组内容，用？：来取消分组捕获

match一般不用来分组捕获，str.match(reg);
match在分组捕获中是不常用的,因为只能把大正则匹配的内容捕获到,对于小分组捕获的内容是无法获取的