
>php基础&实现 

1. 写一个邮箱验证(后缀@xiaoxinyong.com)【正则表达式】 
```
   $rule = "/^[0-9a-zA-Z]+@xiaoxinyong.com$/i";   
   preg_match($rule,$email) 
```
2. 输出N天以前的日期
```
   echo date('Y-m-d',strtotime('-N day'));
```
3. 实现中文字符串截取的方法
```
  header("Content-type: text/html; charset=utf-8");
  echo mb_substr('rrr我爱中国',1,3,'utf-8');
```
4. php获取客户端和服务端ip
```
获取客户端ip
  echo $_SERVER['REMOTE_ADDR'];
  echo getenv('REMOTE_ADDR');
获取服务端ip


```
5. php获取外部变量的方法
6. php数组排序的函数、以及区别
7. 检测一个变量是否设置值？是否为空？
8. 用什么方法获取指定网址的内容
9. 求两个日期的差数 如 2011-5-3到2012-1-1
