### Инструкция по добавлению новых ресурсов в CSP 
CSP настроен через middleware, использующую библиотеку `express-csp-header`.

1. Создайте константу для вашего ресурса в файле `cspConstants.ts`;
2. Добавьте константу в массив соответствующей [директивы](https://developer.mozilla.org/en-US/docs/Glossary/Fetch_directive) `cspMiddleware`. 

[default-src](https://developer.mozilla.org/en-US/docs/Web/HTTP/Headers/Content-Security-Policy/default-src) служит запасным вариантом для других директив выборки CSP.

**Пример**:
```
const GOOGLE_FONTS = 'fonts.googleapis.com';

'font-src': [GOOGLE_FONTS],
```