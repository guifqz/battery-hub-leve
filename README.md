# Battery Hub Leve

Bateria do mouse e do fone na barra de tarefas do Windows. É o [Battery Hub](https://github.com/battery-hub/battery-hub) com a
tela original e o resto passado de Electron para Rust: parado, usa menos de 5 MB de memória.

Versão pessoal, não oficial, sem ligação com os autores do Battery Hub. Aqui ficam só as versões publicadas.

Só reconhece dois aparelhos: o mouse **Rapoo VT7 Max** (receptor sem fio) e o fone **MCHOSE V9 Pro 2**. Para outros, use
o Battery Hub original.

## Instalar

1. Baixe o [BatteryHubLeve.exe](https://github.com/guifqz/battery-hub-leve/releases/latest/download/BatteryHubLeve.exe).
2. Abra e responda **Sim** à pergunta de instalar. Não pede administrador.

Ele vai para `%LOCALAPPDATA%\Programs\BatteryHubLeve`, ganha um atalho no menu Iniciar e abre com o Windows (dá para desligar em
Settings). Respondendo **Não**, roda sem instalar.

Para desinstalar: Configurações > Aplicativos > Aplicativos instalados > Battery Hub Leve. Ele pergunta se apaga os ajustes e o
histórico.

## Na barra de tarefas

O fone e o mouse aparecem ao lado da setinha, cada um com a porcentagem. No mouse, a linha embaixo mostra o perfil ativo:
vermelha é o perfil 1 (Factory Config) e verde é o perfil 2. Número vermelho é bateria com 20% ou menos.

Um clique mostra as baterias, dois cliques abrem a janela e o botão direito abre o menu. Em Settings dá para trocar por
ícones na bandeja.

## Atualização

Ele procura versão nova aqui no GitHub ao abrir e a cada hora. Quando acha, baixa, confere a assinatura digital e só então
troca. Se a versão nova não abrir, volta para a anterior. O programa só fala com o GitHub; com a
janela aberta, o WebView2 do Windows, que mostra a tela, pode fazer conexões próprias.

## Licença

A tela, os desenhos, os textos e as regras vêm do Battery Hub, sob a licença MIT:

```
MIT License

Copyright (c) 2026 Battery Hub contributors

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```
