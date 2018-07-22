angular 5 开发

ng generate component xxx 创建一个名为 xxx 的组件 这个时候会生成一个 xxx 目录的文件夹 下面有 xxx.component.css|.html|.ts|.spec.ts


ng generate service xxx 创建 xxx.service.ts|spec.ts

ng generate module app-routing --flat --module=app 创建 app-routing.module.ts|spec.ts

--flat 把这个文件放进了 src/app 中，而不是单独的目录中。
--module=app 告诉 CLI 把它注册到 AppModule 的 imports 数组中。

npm install angular-in-memory-web-api --save 安装一个内存 web api 包