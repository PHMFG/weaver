<img src="docs/marca/capa.png" alt="weaver: Notas que você tece do seu jeito." width="100%">

**O Weaver escreve páginas e bancos de dados.** A mesma página aparece como texto, em blocos ou em uma grade livre, e cada uma é um arquivo `.md` comum, em uma pasta sua.

O tecelão é amarelo-vivo, com máscara preta. Ele tece o ninho com fibras, nó por nó.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/marca/icones/blocos-escuro.svg"><img src="docs/marca/icones/blocos-claro.svg" width="20" height="20" alt=""></picture>&nbsp; O que ele vai fazer

| Parte | O que faz |
| :- | :- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/marca/icones/linha-escuro.svg"><img src="docs/marca/icones/linha-claro.svg" width="20" height="20" alt=""></picture> **Linha** | Escrever em Markdown, com as marcas só onde está o cursor |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/marca/icones/blocos-escuro.svg"><img src="docs/marca/icones/blocos-claro.svg" width="20" height="20" alt=""></picture> **Blocos** | Montar a página em pilha ou em colunas |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/marca/icones/grade-escuro.svg"><img src="docs/marca/icones/grade-claro.svg" width="20" height="20" alt=""></picture> **Grade** | Pôr cada peça onde você quiser, sem perder o texto |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/marca/icones/tabela-escuro.svg"><img src="docs/marca/icones/tabela-claro.svg" width="20" height="20" alt=""></picture> **Bancos** | Cada linha é uma página, vista em tabela, quadro ou agenda |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/marca/icones/link-escuro.svg"><img src="docs/marca/icones/link-claro.svg" width="20" height="20" alt=""></picture> **Ligações** | Páginas que se citam e imagens do Magpie, sem cópia |
| <picture><source media="(prefers-color-scheme: dark)" srcset="docs/marca/icones/codigo-escuro.svg"><img src="docs/marca/icones/codigo-claro.svg" width="20" height="20" alt=""></picture> **Trabalhar com o seu agente** | O agente de IA edita pela CLI, e você vê e desfaz o que ele fez |

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/marca/icones/tarefa-escuro.svg"><img src="docs/marca/icones/tarefa-claro.svg" width="20" height="20" alt=""></picture>&nbsp; Situação

As telas estão desenhadas e aprovadas. O Weaver é o último da ordem: primeiro vem o [Rookery](https://github.com/PHMFG/rookery), a base dos apps, e depois o [Magpie](https://github.com/PHMFG/magpie). Aqui já estão as regras do projeto e a verificação automática.

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/marca/icones/codigo-escuro.svg"><img src="docs/marca/icones/codigo-claro.svg" width="20" height="20" alt=""></picture>&nbsp; Rodar no seu Mac

Ainda não há app para abrir. Para conferir o repositório:

```bash
git clone https://github.com/PHMFG/weaver
```

```bash
cd weaver && git config core.hooksPath .githooks && cargo xtask verificar
```

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/marca/icones/cor-escuro.svg"><img src="docs/marca/icones/cor-claro.svg" width="20" height="20" alt=""></picture>&nbsp; A marca

Uma cor só, sempre chapada. No claro, a janela inteira é amarela. No escuro, o amarelo fica na placa atrás do nome.

<img src="docs/marca/paleta.png" alt="Amarelo #FFC100, preto #0A0A0A e texto no claro #7A5800" width="432">

<a href="https://github.com/PHMFG/rookery"><img src="docs/marca/feito-com-rookery.svg" alt="feito com rookery" width="209"></a>

## A família

<table><tr><td width="33%"><a href="https://github.com/PHMFG/rookery"><img src="docs/marca/familia/rookery.png" alt="rookery"></a><br>A base em Rust</td><td width="33%"><a href="https://github.com/PHMFG/magpie"><img src="docs/marca/familia/magpie.png" alt="magpie"></a><br>Guarda e acha as suas referências</td><td width="33%"><a href="https://github.com/PHMFG/weaver"><img src="docs/marca/capa.png" alt="weaver"></a><br>Notas que você tece do seu jeito</td></tr></table>

## Licença

O código é público, mas não é aberto. Uma pessoa pode usar e modificar só para uso pessoal. Uma empresa pode instalar e hospedar para uso próprio, sem modificar. Ninguém pode distribuir, vender nem oferecer como serviço. O texto que vale está em [LICENSE](LICENSE).
