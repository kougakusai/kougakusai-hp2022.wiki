* `src/`以下から`import`する時は`src/`を省略可能。

```ts
import { Button } from 'components/Button';
```

* `public/`は`@public`で指定可能。

```ts
import { image } from '@public/image.png';
```