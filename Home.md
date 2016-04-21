Welcome to the yeru130.github.io wiki!

var str="<title>项目目录</title>";
var reg=/^(?:\<title\>)(.*)(?:\<\/title\>)$/;
reg.exec(str);
["<title>项目目录</title>", "项目目录"]
正则表达式之分组捕获，分组捕获要用reg.exec(str); 分组捕获首先会显示你捕获的这个字符串，第二个捕获才是分组内容，用？：来取消分组捕获

match一般不用来分组捕获，str.match(reg);