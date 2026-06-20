1. 自定义SSR(Server-Side Rendering)。SPA(Single Page Application)
- SSR
- SSG(Static Site Generation) 构建时生成静态HTML文件
- ISR(Incremental Static Regeneration) 结合了SSR和SSG的优点，允许在构建时生成静态HTML文件，并在运行时根据需要重新生成这些文件。（jamstack）

SSR目的：
1. SEO、GEO（claude / gpt）
2. 首屏加载性能

SSR框架
1. nextjs
2. nuxt
3. astro
4. react-router
5. waku（jotai zustand）
6. vite + tanstack start + cloudflare worker


自定义SSR框架
1. 8年前 create react app CSR项目运行了5年
	- 线上绝对稳定
	- 每天都有线上迭代
2. 性能
	- nextjs12 SSR渲染速度慢
	- 内存高
	- 冷启动慢（家在的资源多 5000ms
3. 安全问题
4. 每个版本都是breaking change
5. 稳定性：服务降级 SSR => CSR( window.__APP_SSR_DATA__ )，如果SSR失败，回退到CSR渲染，保证用户体验不受影响。
nginx / cloudflare worker
error_page 403 500 503 401 / index.html;
6. 扩展性
	- module federation（分布式渲染）
	- middleware（中间件）

7. 安全特性
- SRI（Subresource Integrity，子资源完整性）是一种安全特性，允许浏览器验证从第三方源加载的资源（如脚本或样式表）的完整性。通过提供资源的哈希值，浏览器可以确保加载的资源未被篡改，从而防止潜在的安全威胁。

- nonce（一次性随机数）是一种安全机制，常用于防止跨站脚本攻击（XSS）。在使用nonce时，服务器会为每个请求生成一个唯一的随机数，并将其包含在HTML文档中。浏览器在执行内联脚本时，会检查该脚本是否具有与服务器生成的nonce匹配的值，如果匹配，则允许执行，否则会阻止执行。这种机制有效地防止了未经授权的脚本执行，提高了应用程序的安全性。



0614作业：
1. tanstack-start router 和 server side 数据预去取



2. serverless
- cloudflare worker
- aws lambda