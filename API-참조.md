### 브라우저에서 사용할 경우
html 파일 상단에 `<script>` 태그를 추가합니다:
```html
<script type="text/javascript" src="yaksok.min.js"></script>
```

### node.js에서 사용할 경우
```sh
npm install --save yaksok
```
```js
var yaksok = require('yaksok');
```

### API

#### yaksok.Parser
#### yaksok.Compiler
#### yaksok.Plugin
#### yaksok.impl.JsTargetCompiler
#### yaksok.plugin.ConstantFolder
#### yaksok.context.CommonContext
