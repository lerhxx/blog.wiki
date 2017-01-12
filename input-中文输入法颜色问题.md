CSS:
    input {
         color: #fff;
    }

问题：
有些情况下，使用中文输入法时，input 的字体颜色却是黑色的，blur 之后变成 CSS 设置的颜色。

解决方法：
CSS：
    input {
         color: #fff;
         -webkit-text-fill-color: #fff;
    }