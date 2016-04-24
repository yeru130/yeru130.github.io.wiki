Welcome to the yeru130.github.io wiki!

正则引用

var str="<title>项目目录</title>";
var reg=/^(?:\<title\>)(.*)(?:\<\/title\>)$/;
reg.exec(str);
["<title>项目目录</title>", "项目目录"]
//正则的修饰符:i、m、g
    //g(global):全局匹配
    //i(ignoreCase):忽略大小写进行匹配
    //m(multiline):匹配换行

    //1、exec
    //1)首先验证当前的字符串是否和正则匹配,如果不匹配,捕获的结果是null;
    //2)如果匹配,接下来把符合正则的内容捕获到
    //->结果是一个数组
    //数组中的第一项是捕获的内容
    //index是捕获内容开始的索引
    //input是捕获的原始字符串

    //2、执行一次exec只把第一个和正则匹配的捕获到;但是在默认的情况下,我们执行第二次捕获的内容还是第一个匹配的; ->正则捕获的"懒惰性"
    //->reg.lastIndex:下一次正则捕获的开始查找的索引位置 ->正则的懒惰新就是因为默认情况下lastIndex值都是0,我们不管执行几次exec,都是从字符串的开始位置查找,那么每一次捕获到的都是第一个符合的内容

    //->如何解决正则的懒惰性?->在正则末尾增加修饰符g
    //    var reg = /\d+/g;//->new RegExp("\\d+", "g");
    //    var str = "yeru2015yeru2016,2017 is good year,2018 is good good year~~";
    //    var res = reg.exec(str);
    //    console.log(res);//->["2015"...]
    //
    //    console.log(reg.lastIndex);//->11
    //    res = reg.exec(str);
    //    console.log(res);//->["2016"...]

    //想要捕获一个字符串中所有和正则匹配的,我们首先需要加一个全局修饰符g,解决捕获的懒惰性,然后想要捕获几次就执行几次exec(可以用while循环)
    //    var reg = /\d+/g;
    //    var str = "yeru2015yeru2016,2017 is good year,2018 is good good year~~";
    //    var ary = [];
    //    var res = reg.exec(str);
    //    while (res) {//->res!==null
    //        ary[ary.length] = res[0];
    //        res = reg.exec(str);
    //    }
    //    console.log(ary);

    //其实生活没有这么麻烦,我们需要简单的处理?
    //    var reg = /\d+/g;
    //    var str = "zhufeng2015peixun2016,2017 is good year,2018 is good good year~~";
    //    var ary = str.match(reg);//->exec是正则方法 reg.exec(str) ->match是字符串的方法 str.match(reg) 都是一个意思:把所有和正则相匹配的都捕获到(前提条件,正则中必须加全局修饰符g)
    //    console.log(ary);//->["2015", "2016", "2017", "2018"]


    //下述是分析过程:
    //    //console.log(reg.lastIndex);//->0
    //    var res = reg.exec(str);
    //    console.log(res);//->["2015", index: 7, input: "zhufeng2015peixun2016"]
    //
    //    //console.log(reg.lastIndex);//->0 第一次捕获完成后,我们的lastIndex还是0,那么第二次捕获的时候还是从字符串开始位置查找
    //    //reg.lastIndex = 11;//->我们手动修改lastIndex的值是起不到任何的作用的
    //
    //    res = reg.exec(str);
    //    console.log(res);//->["2015", index: 7, input: "zhufeng2015peixun2016"]

    //3、正则捕获除了懒惰性以外还有贪婪性->每一次捕获的时候是按照当前匹配最长的结果捕获的,例如：2和2015都符合\d+,但是我们捕获的是"2015"而不是"2"
    //    var reg = /\d+/g;
    //    var str = "zhufeng2015";
    //    console.log(str.match(reg));//->["2015"]

    //解决贪婪性?->在量词元字符后面加一个?,代表取消捕获时候的贪婪性;
    //    var reg = /\d+?/g;
    //    var str = "zhufeng2015";
    //    console.log(str.match(reg));//->["2", "0", "1", "5"]

    如何解决正则的懒惰性?->在正则末尾增加修饰符g
正则表达式之分组捕获，分组捕获要用reg.exec(str); 分组捕获首先会显示你捕获的这个字符串，第二个捕获才是分组内容，用？：来取消分组捕获

match一般不用来分组捕获，str.match(reg);
match在分组捕获中是不常用的,因为只能把大正则匹配的内容捕获到,对于小分组捕获的内容是无法获取的


//分组的第二个作用:可以把一个大正则匹配的内容中的某一个部分捕获到
    //->在正则捕获中,如果当前的正则有小分组,那么不仅仅把大正则匹配的内容捕获到,而且把小分组匹配的内容也捕获到了

    //->把当前字符串中符合 珠峰xxxx 的都捕获到,并且还可以得到具体的数字
    //var str = "welcome to 珠峰2015~~,珠峰2016会做的更好,欢迎大家向往珠峰2017~~";
    //var reg = /珠峰(\d{4})/g;

    //console.log(reg.exec(str));//->["珠峰2015", "2015", index:...]
    //console.log(reg.exec(str));//->["珠峰2016", "2016"...]
    //console.log(reg.exec(str));//->["珠峰2017", "2017"...]

    //数组(ary)中的第一项是大正则捕获的内容->ary[0]
    //数组中的第二项是第一个分组捕获的内容->ary[1]
    //index:当前大正则捕获内容的开始的索引的位置
    //    var regAry = [];
    //    var groupFir = [];
    //    var res = reg.exec(str);
    //    while (res) {
    //        regAry.push(res[0]);
    //        groupFir.push(res[1]);
    //        res = reg.exec(str);
    //    }
    //    console.log(regAry);//->["珠峰2015", "珠峰2016", "珠峰2017"]
    //    console.log(groupFir);//->["2015", "2016", "2017"]


    //console.log(str.match(reg));//->["珠峰2015", "珠峰2016", "珠峰2017"] match在分组捕获中是不常用的,因为只能把大正则匹配的内容捕获到,对于小分组捕获的内容是无法获取的


//分组的第二个作用:可以把一个大正则匹配的内容中的某一个部分捕获到
    //->在正则捕获中,如果当前的正则有小分组,那么不仅仅把大正则匹配的内容捕获到,而且把小分组匹配的内容也捕获到了

    //->把当前字符串中符合 珠峰xxxx 的都捕获到,并且还可以得到具体的数字
    //var str = "welcome to 珠峰2015~~,珠峰2016会做的更好,欢迎大家向往珠峰2017~~";
    //var reg = /珠峰(\d{4})/g;

    //console.log(reg.exec(str));//->["珠峰2015", "2015", index:...]
    //console.log(reg.exec(str));//->["珠峰2016", "2016"...]
    //console.log(reg.exec(str));//->["珠峰2017", "2017"...]

    //数组(ary)中的第一项是大正则捕获的内容->ary[0]
    //数组中的第二项是第一个分组捕获的内容->ary[1]
    //index:当前大正则捕获内容的开始的索引的位置
    //    var regAry = [];
    //    var groupFir = [];
    //    var res = reg.exec(str);
    //    while (res) {
    //        regAry.push(res[0]);
    //        groupFir.push(res[1]);
    //        res = reg.exec(str);
    //    }
    //    console.log(regAry);//->["珠峰2015", "珠峰2016", "珠峰2017"]
    //    console.log(groupFir);//->["2015", "2016", "2017"]


    //console.log(str.match(reg));//->["珠峰2015", "珠峰2016", "珠峰2017"] match在分组捕获中是不常用的,因为只能把大正则匹配的内容捕获到,对于小分组捕获的内容是无法获取的

    //太麻烦了
    //    var ary = str.match(reg);
    //    console.log(ary);//->["珠峰2015", "珠峰2016", "珠峰2017"]
    //
    //    for (var i = 0; i < ary.length; i++) {
    //        console.log(ary[i].substring(2));
    //    }

    //把一个身份证号码中有用的数字获取到
    //var reg = /^(\d{2})(\d{4})(\d{4})(\d{2})(\d{2})\d{2}(\d)(?:\d|X)$/;
    //var str = "130828199012040617";
    //大正则和字符串匹配一次,只需要执行一次exec就可以把大正则匹配的内容捕获到了;
    //var ary = reg.exec(str);//->["130828199012040617", "13", "0828", "1990", "12", "04", "1", index: 0, input: "130828199012040617"]
    //ary[0] ->大正则捕获的内容
    //ary[1] ->第一个分组捕获的内容
    //ary[2] ->第二个分组捕获的内容
    //...
    //ary[6] ->第六个分组捕获的内容
    //aey[7] ->最后一个分组捕获的内容 但是我们发现最后一个分组的内容没有用,不需要捕获就可以了;但是发现我们的最后一个分组的小括号不能去,因为它是改变默认的优先级作用;->写了分组但是不想捕获->?: 对于分组来说,是只匹配,不捕获

    //    var reg = /^(\d{2})(\d{4})(\d{4})(\d{2})(\d{2})\d{2}(\d)(?:\d|X)$/;
    //    var str = "130828199012040617";
    //    console.log(str.match(reg));


    var str = "21.50 25.60 28.70";
    var reg = /(\d+(\.\d+))(0)/g;
    console.log(reg.exec(str));//->["21.5", "21.5", ".5","0"..]
    console.log(reg.exec(str));//->["25.6", "25.6", ".6","0"..]
    console.log(reg.exec(str));//->["28.7", "28.7", ".7","0"..]



//需求:我想写个正则把如下规律的单词匹配到
    //"foot"、"wood"、"good"、"book"、"week"、"door"... 中间的两个字母一模一样
    //var reg = /^[a-zA-Z]([a-zA-Z])\1[a-zA-Z]$/;
    //console.log(reg.test("week"));//->true
    //console.log(reg.test("foot"));//->true

    //正则中的\1的意思? 和前面第一个分组出现一模一样的内容,同理\2出现和第二个分组一模一样的内容....

    var reg = /^(\d)(\d)\2\1$/;
    console.log(reg.test("1221"));//->true
    console.log(reg.test("1222"));//->false
