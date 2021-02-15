官方指南 (英文): https://tailwindcss.com/docs/installation

---

1. 安装依赖，请根据项目中 _Koot.js_ 的版本选择命令

```bash
# koot >= 0.15
> yarn add -D tailwindcss

# koot < 0.15
> yarn add -D tailwindcss@npm:@tailwindcss/postcss7-compat @tailwindcss/postcss7-compat
```

2. 修改 _PostCSS_ 配置文件 (`/postcss.config.js`)，在 `plugins` 下添加 `tailwindcss: {},`，完整结构如下

```javascript
// postcss.config.js
module.exports = {
    plugins: {
        tailwindcss: {},
        autoprefixer: {},
        cssnano: {
            // ...
        },
    }
}
```

3. 运行如下命令

```bash
> npx tailwindcss init
```

4. 在项目根层组件 (用新模板创建的项目通常为 `/src/views/app.jsx`) 的文件顶部添加如下代码

```jsx
// src/views/app.jsx
import "tailwindcss/tailwind.css";
```

5. 修改 _Tailwind CSS_ 配置文件 (`/tailwind.config.js`)，在 `purge` 数组中添加内容，结果如下

```javascript
// tailwind.config.js
module.exports = {
    // ...
    purge: [
        './src/**/*.jsx',
        './src/**/*.tsx',
        './src/**/*.html',
        './src/**/*.ejs',
    ],
    // ...
}
```

6. 根据项目需求修改 _Tailwind CSS_ 配置文件 (`/tailwind.config.js`)，请查阅[官方配置文档](https://tailwindcss.com/docs/configuration)

完成！

---

**效果图**

![Koot.js 项目接入 Tailwind CSS 效果图](https://user-images.githubusercontent.com/1946774/107924438-e069fd80-6fad-11eb-8e30-0b450b72a43e.png)