Para migrar vindo do Grimório✨ 6.X ou anterior para a versão mais atual, é necessário mudar o path de importação do CSS. Isso também vale para todas as variações `grimorio-ui-[version].afiliados.tgz` do Grimório✨.

```js
// ❌ Antigo CSS
import '[path/to/node_modules]/@b2wads/grimorio-ui/grimorio-ui.min.css';

// ✔️ Novo CSS
import '[path/to/node_modules]/@b2wads/grimorio-ui/css/grimorio-ui.min.css';