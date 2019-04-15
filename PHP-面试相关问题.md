## 列举出几种你知道的PHP遍历或者迭代数组的方法

## PHP发送HTTP请求的6种方法

方法1: 用 `file_get_contents` 以get方式获取内容：

```js
$url='https://wenda.shukaiming.com/';

echo file_get_contents($url);
```
方法2: 用fopen打开url, 以get方式获取内容：

```js
//r标识read，即标识只读
$fp = fopen($url, 'r');

stream_get_meta_data($fp);

while(!feof($fp)) {

$body.= fgets($fp, 1024);

}

echo $body;

fclose($fp);
```

方法3：用 file_get_contents函数,以post方式获取url

```js
$data = array (‘foo' => ‘bar');

$data = http_build_query($data);


$opts = array (

'http' => array (

'method' => 'POST',

'header'=> 'Content-type: application/x-www-form-urlencodedrn' .

'Content-Length: ' . strlen($data) . '\r\n',

'content' => $data

)

);


$context = stream_context_create($opts);

$html = file_get_contents('https://wenda.shukaming.com', false, $context);


echo $html;
```

方法4：用fsockopen函数打开url，以get方式获取完整的数据，包括header和body,fsockopen需要 PHP.ini 中 allow_url_fopen 选项开启

```js
function get_url ($url,$cookie=false)

{

$url = parse_url($url);

$query = $url[path].”?”.$url[query];

echo $query;

$fp = fsockopen( $url[host], $url[port]?$url[port]:80 , $errno, $errstr, 30);

if (!$fp) {

return false;

} else {

$request = "GET $query HTTP/1.1\r\n";

$request .= "Host: $url[host]\r\n";

$request .= "Connection: Close\r\n";

if($cookie) $request.="Cookie:  $cookien";

$request.="\r\n";

fwrite($fp,$request);

while(!@feof($fp)) {

$result .= @fgets($fp, 1024);

}

fclose($fp);

return $result;

}

}

//获取url的html部分，去掉header

function GetUrlHTML($url,$cookie=false)

{

$rowdata = get_url($url,$cookie);

if($rowdata)

{

$body= stristr($rowdata,”\r\n\r\n”);

$body=substr($body,4,strlen($body));

return $body;

}


return false;

}
```
方法5：用fsockopen函数打开url，以POST方式获取完整的数据，包括header和body

```js
function HTTP_Post($URL,$data,$cookie, $referrer="")

{

// parsing the given URL

$URL_Info=parse_url($URL);


// Building referrer

if($referrer=="") // if not given use this script as referrer

$referrer="111";


// making string from $data

foreach($data as $key=>$value)

$values[]="$key=".urlencode($value);

$data_string=implode("&",$values);


// Find out which port is needed – if not given use standard (=80)

if(!isset($URL_Info["port"]))

$URL_Info["port"]=80;


// building POST-request:

$request.="POST ".$URL_Info["path"]." HTTP/1.1\n";

$request.="Host: ".$URL_Info["host"]."\n";

$request.="Referer: $referer\n";

$request.="Content-type: application/x-www-form-urlencodedn";

$request.="Content-length: ".strlen($data_string)."\n";

$request.="Connection: closen";


$request.="Cookie:  $cookien";


$request.="\n";

$request.=$data_string."\n";


$fp = fsockopen($URL_Info["host"],$URL_Info["port"]);

fputs($fp, $request);

while(!feof($fp)) {

$result .= fgets($fp, 1024);

}

fclose($fp);


return $result;

}
```
方法6:使用curl库，使用curl库之前，可能需要查看一下php.ini是否已经打开了curl扩展

```js
$ch = curl_init();

$timeout = 5;

curl_setopt ($ch, CURLOPT_URL, 'http://wenda.shukaiming.com');

curl_setopt ($ch, CURLOPT_RETURNTRANSFER, 1);

curl_setopt ($ch, CURLOPT_CONNECTTIMEOUT, $timeout);

$file_contents = curl_exec($ch);

curl_close($ch);


echo $file_contents;
```

## const,static,public,private,protected的区别
* const: 定义常量，一般定义后不可改变
* static: 静态，类名可以访问
* public: 表示全局，类内部外部子类都可以访问；
* private: 表示私有的，只有本类内部可以使用；
* protected: 表示受保护的，只有本类或子类或父类中可以访问；
定义常量也可用 define 定义。
* const与define在定义常量时会有如下区别：
* const用于类成员变量，一经定义不可修改，define用于全局常量，不可用于类成员变量的定义， 
* const可在类中使用，define不能。
* const定义的常量大小写敏感，而define可通过第三个参数(为TRUE表示大小写不敏感)来指定大小写是否敏感。 
在运行时定义一个常量。define('TXE',100,TRUE);
* const不能在条件语句中定义常量，而define函数可以。if($a>10){define('LE','hello');}

```js
class Demo
{

    //定义常量【自php5.3后】,一个常量是属于一个类的，而不是某个对象的
    //不可改变的
    const EVENT = 'const';

    static $event = 'static';

    public $eventPublic = 'public';

    private $eventPrivate = 'private';

    protected $eventProtected = 'protected';


    public function test()
    {
        //使用self访问类中定义的常量
        echo self::EVENT.'<br/>';

        //同常量一样使用self
        echo self::$event.'<br/>';

        //公共变量，受保护的变量，私密的变量通过$this访问
        echo $this->eventPublic.'<br/>';

        //受保护的和私密的变量只能在当前类中访问
        echo $this->eventPrivate.'<br/>';
        echo $this->eventProtected.'<br/>';
    }


    //魔术方法
    public function __get($name)
    {
        return $this->$name;
    }

}


class One extends Demo
{

    public function testOne()
    {
        //可继承父级使用parent访问
        echo parent::EVENT.'<br/>';
        echo parent::$event.'<br/>';

        //也可通过父类直接访问
        echo Demo::EVENT.'<br/>';
        echo Demo::$event.'<br/>';

        //继承父级中的成员变量后，只能访问公共变量
        //私有变量和受保护的变量不能在子类中访问
        echo $this->eventPublic;

    }

}
$obj_1 = new Demo;
$obj_1->test();
echo "=================<br/>";
$obj = new One;
$obj->testOne();
```
运行结果:
```js
const
static
public
private
protected
=================
const
static
const
static
public
```
## flush()、ob_flush()、ob_end_flush()三者的区别：

首先，说下buffer，它是一个内存地址空间，为4096（1kb）【在php.ini配置文件中找到output_buffering配 置】，php有php output_buffering机制，php代码在执行的时候，并不是立即将内容输出，而是想将echo/print内容输出到buffer,buffer满的时候才会将数据交给系统内核交由tcp传给浏览器显示，当开启php php output_buffering机制（默认是开启的，可以通过ob_start()函数开启）后，只有当php buffer中的数据达到了设置值，才会将buffer中 的数据发送给浏览器。

但是浏览器也是有缓存的，一些版本的浏览当数据达到256字节的时候才输出内容，flush()可以将等待输出的内容立即发送到客户端，而ob_flush()只有等待到buffer满的时候才输出。

这里为大家举一个简单的例子，作为验证：
```js
//防止浏览器的缓存
echo str_repeat(" ",1024);
for($i=0;$i<5;$i++){
 echo $i;
 sleep(1);
 flush();//会每隔1s输出一个数字，如果使用ob_flush()则会等待5s一起输出
}
```

## PHP中的call_user_func()与call_user_func_array()简单理解
call_user_func:把一个参数作为回调函数调用

用法说明：
```js
call_user_func ( callable $callback [, mixed $parameter [, mixed $... ]] ) : mixed
```
参数说明：

第一个参数$callback作为回调函数，其它参数都是回调函数的参数。

$parameter：传入回调$callback函数的参数，这里的参数注意不能引用传递。

下面简单例子分别说明了在不同情况下使用call_user_func:
```js
//先引用，后执行
function _call($call){
    echo $call++.'<br/>';
    echo $call++.'<br/>';
    return $call;
}
$rs = call_user_func('_call',1);
var_dump($rs);

//结果
//1
//2
//int(3)
```
先执行，后引用
```js
$arg = 1;
call_user_func(function ($call){
    echo ++$call.'<br/>';
    echo ++$call.'<br/>';
},$arg);

//结果为2，3
```
回调函数不传值，通过func_get_arg和func_get_args获取参数
```js
$argOne = 1;
$argTwo = 2;
call_user_func(function (){
    //获取第几个参数
    $arg = func_get_arg(0);
    var_dump($arg);
    echo '<br/>';
    //获取所有的参数，并以数组的形式返回
    $args = func_get_args();
    var_dump($args);
    //获取参数个数
    $argNum = func_num_args();
    echo "<br/>";
    var_dump($argNum);
},$argOne,$argTwo);

//结果为
int(1) 
array(2) { [0]=> int(1) [1]=> int(2) } 
int(2)
```
调用类方法：

调用类中的静态方法有两种形式，而调用public方法第一个参数只能为数组
```js
class Func{

    static public function _One(){
        $str = "THE CLASS NAME IS".__CLASS__." AND CLASS STATIC METHOD IS ".__METHOD__;
        $argNum = func_num_args();
        if($argNum){
            $arg = func_get_arg(0);
            return $str.' and argument is '.$arg;
        }else{
            return $str;
        }
    }


    public function _Two($num){
        return $num ? $num + 1 : $num;
    }

}

echo "<br/>";
//调用类的静态方法
var_dump(call_user_func('Func::_One','one'));
echo '<br/>';
var_dump(call_user_func(['Func','_One']));

$num = 4;
$o = new Func;
//调用类普通方法
$return = call_user_func(array($o,'_Two'),$num);
echo '<br/>';
var_dump($return);

结果：
string(79) "THE CLASS NAME ISFunc AND CLASS STATIC METHOD IS Func::_One and argument is one" 
string(59) "THE CLASS NAME ISFunc AND CLASS STATIC METHOD IS Func::_One" 
int(5)
```
调用有命名空间的类时call_user_func的用法与上面的同理
```js
//调用静态方法
call_user_func(array(__NAMESPACE__.'\StaticDemo','_One'),100);
call_user_func('App\StaticDemo::_One',200);
//调用public方法
call_user_func(array($obj,'_Two'),2,3,4);
```
最后：

和call_user_func函数类似的还有call_user_func_array,call_user_func_array的作用和call_user_func的作用一样，

不同的是call_user_func用回调函数处理字符，而call_user_func_array用回调处理数组，也就是说call_user_func_array的参数二只能为数组。
## PHP易错面试题3道
```js
<?phpclass SomeClass{

    private $properties = [];
    public function __set($name, $value)
    {
       $this->properties[$name] = $value;
    }
    public function __get($name)
    {
        return $this->properties[$name];
    }}

$obj = new SomeClass();

$obj->name = 'phpgod';

$obj->age = 2;

$obj->gender = 'male';

var_dump($obj->name);

//output:string(6) "phpgod"

var_dump(isset($obj->name));

//output:bool(false)，你的答案对了吗？为什么
<?php
   //第2题：
    $arr = [1,2,3];
    foreach($arr as &$v) {
        //nothing todo.
    }
    foreach($arr as &$v) {
        //nothing todo.
    }
    var_export($arr);
    //output:array(0=>1,1=>2,2=>2)，你的答案对了吗？为什么?>
```
## 数组交集array_intersect,array_intersect_assoc,array_inter_key函数的小问题
求两个数组的交集问题可以使用array_intersect(),array_inersect_assoc,array_intersect_key来实现，其中array_intersect()函数是求两个数的交集

返回一个交集共有元素的数组（只是数组值得比较）、array_intersect_assoc()函数是将键值和值绑定，一起比较交集部分、array_intersect_key()函数是将两个数组的键值进行比较，返回键值交集的数组。
但实际应用中也遇到了一些小问题，正如下： 
　　实例： 


<?PHP 
$array = array("red"=>"Red","green"=>"red4","Red15"=>"Red",7=>"Level","Width"=>"Red","azzzz1"=>"art","peak"=>158);
$array1 = array("red"=>"Red2","greena"=>"red","Red15"=>"Red",7=>"Level","Width"=>"Red","azzzz"=>"art","peak"=>158);
$num = array_intersect($array,$array1); 
print_r ($num); 
echo "<br />"; 
$num = array_intersect_assoc($array,$array1); 
print_r($num); 
echo "<br />"; 
$num = array_intersect_key($array,$array1); 
print_r ($num); 
?> 


　运行结果： 


Array ( [red] => Red [Red15] => Red [7] => Level [Width] => Red [azzzz1] => art [peak] => 158 ) 
Array ( [Red15] => Red [7] => Level [Width] => Red [peak] => 158 ) 
Array ( [red] => Red [Red15] => Red [7] => Level [Width] => Red [peak] => 158 ) 


总结： 
　　　　1.array_intersect()函数进行的比较只有数组值的比较，而且存在如”Red“和”Red2“比较时会返回"Red"，反之则不会返回"Red2"; 
　　　　2.array_intersect_assoc()函数是将数组的值与键值一起比较，而且不会存在array_intersect的情况，适用于较严格的比较； 
　　　　3.array_intersect_key()函数适用于比较两个数组键值的交集，返回的并不只有键值，而是键值和对应的数组值。