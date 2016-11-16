项目目录：
```
|--public
   |--images
      |--default.jpg
|--models
   |--users.js
|--app.js
```

app.js 中，将静态资源路径设置为
```
app.use(express.static(path.join(__dirname, 'public')));
```
当引用项目中的静态资源时，若使用的是相对路径，只需相对于启动文件 app.js 中设置的路径，这里是 public 文件。因此，在 users.js 中，设置默认图片路径为
```
let avaUrl = 'images/default.jpg';
```