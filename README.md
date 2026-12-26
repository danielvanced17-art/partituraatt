# Partitura por Foto

App Android grátis: fotografe uma partitura e toque em qualquer tom, voz e instrumento. A leitura funciona sem internet.

## Instalar

1. Em **Releases**, baixe `PartituraPorFoto.apk`.
2. Abra o arquivo e permita a instalação quando o Android pedir.

Precisa de Android 8 ou mais novo. O app pode errar notas: confira os compassos marcados em vermelho.

## Internet e privacidade

O app usa a internet para:

- abrir sites no Navegador do app, quando você quer;
- ver se há versão nova;
- **só se você aceitar**, mandar as partituras que você corrigiu (a foto inteira e a partitura certa), para o leitor aprender com os erros. Ele pergunta uma vez, não manda seu nome, e dá para desligar em Opções.

Sem aceitar, a foto não sai do aparelho.

## Créditos

Uses homr (https://github.com/liebharc/homr), licensed under AGPL-3.0.

- Leitor forte: [homr](https://github.com/liebharc/homr), código AGPL-3.0. Pesos: homr model weights by the homr contributors, https://github.com/liebharc/homr, licensed under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); usados sem alteração.
- Execução da rede do leitor forte: [ONNX Runtime](https://github.com/microsoft/onnxruntime), da Microsoft (MIT).
- Desenho das partituras: [abcjs](https://github.com/paulrosen/abcjs), de Paul Rosen e Gregory Dyke (MIT).
- Sons: FluidR3 GM, de Frank Wen (2000-2002, 2008) e Toby Smithe (2008) (MIT).
- Treino do leitor próprio: OpenScore Lieder e String Quartets (CC0), PDMX (só obras em domínio público e CC0), Open Hymnal (hinos em domínio público); páginas desenhadas com Verovio (LGPL-3.0).

## Código-fonte

O código-fonte do app será publicado aqui, sob a licença AGPL-3.0.
