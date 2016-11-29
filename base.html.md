##Info
*  __html 기본 마크업__템플릿.
*  주석 처리된 부분은 __프로젝트의 성격에 따라 포함__하되, 특정 프로젝트 내에 존재하는 파일.


##Usage Example
```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge,chrome=1">
    <!--<meta name="viewport" id="viewport" content="width=device-width,initial-scale=1.0,maximum-scale=1.0, minimum-scale=1.0,user-scalable=no">-->
    <meta name="format-detection" content="telephone=no">
    <meta name="keywords" content="" />
    <meta name="description" content="" />
    <title>UnTitle</title>
    <link rel="stylesheet" href="/asset/css/style.min.css" />
</head>
<body>
   <div id="wrapper">

        <!-- s : header -->
        <header class="sc-row">
                header
        </header>
        <!-- e : header -->

        <!-- s : contents -->
        <div class="sc-row">
           <div class="sc-col-1">col-1</div>
           <div class="sc-col-11">col-11</div>
        </div>
        <!-- e : contents -->

        <!-- s : footer -->
        <footer class="sc-row">
                footer
        </footer>
        <!-- e : footer -->

    </div>
  
    <!-- library -->
    <script src="/asset/js/libs.js"></script>
    <!--  <script src="/asset/js/script.js"></script> -->
    <script>
         scripts.....
    </script>

</body>
</html>
```