<div align="center">

<img src="images/logo.png" width="88" alt="Logo do TempLens" />

# TempLens: monitor de temperatura de CPU e GPU para Windows

**Veja a temperatura do seu PC e qual jogo ou programa esquentou ele. Grátis, para Windows 10 e 11.**

### [⬇ Baixar o TempLens para Windows](https://github.com/Ryrden/templens-releases/releases/latest/download/TempLens-win-x64.zip)

**[Conheça o site: templens.ryansouza.dev](https://templens.ryansouza.dev)**

[Instalar](#instalar) · [Privacidade](#privacidade) · [Dúvidas](#dúvidas) · [English](README.md)

<img src="images/templens-cpu-gpu-temperature-monitor.gif" width="900" alt="TempLens, monitor de temperatura de CPU e GPU para Windows: apontar para um pico mostra que o HandBrake estava aberto, e arrastar sobre um jogo dá zoom nele" />

<sub>A janela real em modo demo. As temperaturas são simuladas.</sub>

</div>

As ventoinhas dispararam uma hora atrás. Foi o jogo, o vídeo exportando ou o navegador? O TempLens guarda até 90 dias de
temperatura do processador, da placa de vídeo, do SSD e da placa-mãe em gráficos, e marca qual jogo ou programa pesado estava
aberto em cada momento. A interface do app está em inglês.

## O que ele faz

- **Temperatura ao lado do relógio.** O ícone é o próprio número, em verde, âmbar ou vermelho.
- **O programa por trás do calor.** Jogos e programas pesados aparecem embaixo dos gráficos. Clique em um para ver as temperaturas dele.
- **90 dias de histórico.** Veja o último minuto, os últimos 90 dias ou o período que você quiser, e arraste no gráfico para dar zoom.
- **Aviso quando esquenta demais.** Você escolhe a temperatura do processador, da placa de vídeo e dos discos. É uma notificação por
  episódio, não uma por segundo.
- **Controle das ventoinhas, só se você quiser.** Fixe uma velocidade ou desenhe uma curva. Até lá, a BIOS e o driver de vídeo continuam no comando.
- **Sugestão para a ventoinha da placa de vídeo.** O TempLens aprende quanto uma ventoinha mais rápida realmente esfria a sua placa e
  sugere uma velocidade quando ela esquenta.
- **Atualização em um clique.** Seu histórico e suas configurações continuam como estão.

<img src="images/values-under-the-mouse.png" width="900" alt="Gráfico de temperatura da GPU no TempLens: apontar para um momento mostra a temperatura, o uso, a ventoinha e o jogo que estava aberto" />

<sub>Modo demo, temperaturas simuladas.</sub>

Sem anúncios, sem conta e sem versão paga.

## Instalar

1. **[Baixe o TempLens](https://github.com/Ryrden/templens-releases/releases/latest/download/TempLens-win-x64.zip)** (cerca de 70 MB) e descompacte onde quiser. Ele não tem instalador.
2. Instale o driver **[PawnIO](https://pawnio.eu)** para ver a temperatura do processador. A placa de vídeo e o SSD dispensam.
3. Abra o `TempLens.exe`, aceite o pedido de administrador e olhe ao lado do relógio.

Você precisa do Windows 10 ou 11, de 64 bits.

> [!NOTE]
> O TempLens ainda não tem assinatura digital, então o Windows pode mostrar "O Windows protegeu o computador". Se você baixou por
> esta página, clique em **Mais informações** e depois em **Executar assim mesmo**. Para conferir o arquivo antes, compare com o
> `SHA256SUMS.txt` da [versão](https://github.com/Ryrden/templens-releases/releases/latest):
>
> ```powershell
> Get-FileHash TempLens-win-x64.zip
> ```

## Privacidade

Temperaturas, nomes de programas e histórico ficam no seu PC. O TempLens usa a internet para duas coisas:

- **Atualizações.** Ele pergunta ao GitHub se há versão nova. Dá para desligar.
- **Uma contagem anônima, só se você aceitar.** Ela envia ao Google Analytics um número aleatório e a versão do TempLens.

[Leia exatamente o que fica no PC e o que sai dele](https://templens.ryansouza.dev/privacidade).

## Dúvidas

### Como ver a temperatura do processador no Windows 10 ou 11?

Instale o TempLens e o driver PawnIO, e a temperatura aparece ao lado do relógio. Dê dois cliques no ícone para abrir os gráficos.

### Por que ele pede administrador?

O Windows só deixa programas elevados, com um driver assinado, lerem os sensores do processador e da placa-mãe. O TempLens usa o
[LibreHardwareMonitor](https://github.com/LibreHardwareMonitor/LibreHardwareMonitor) e o PawnIO para isso. Ele nunca muda tensão nem
clock. A única coisa que ele pode mudar no seu hardware é a velocidade das ventoinhas, e só depois que você pede.

### Funciona com o meu processador e a minha placa de vídeo?

O LibreHardwareMonitor conhece muitas peças Intel, AMD e NVIDIA, mas os sensores que aparecem mudam de PC para PC. Até agora o
TempLens foi testado com sensores reais em um PC, com Core i5-13400F e GeForce RTX 4060. Peças AMD e notebooks ainda não foram
testados. Se você testar no seu, [conte o que apareceu](https://github.com/Ryrden/templens-releases/issues).

### Dá para testar sem instalar o driver?

Sim. Rode `TempLens.exe --demo` em um terminal para conhecer o app com temperaturas simuladas.

### O TempLens é open source?

Não. Este repositório tem os downloads e é o lugar para relatar problemas.

### Como desinstalar?

Desligue **Start with Windows** em Settings, feche o TempLens pelo ícone ao lado do relógio e apague o `TempLens.exe`.
[Veja como apagar também o histórico](https://templens.ryansouza.dev/#help).

## Achou um problema?

[Abra um relato](https://github.com/Ryrden/templens-releases/issues/new) com a versão do TempLens, o processador e a placa de vídeo.
Os relatos são públicos, então não inclua dados pessoais.

<div align="center">

### [⬇ Baixar o TempLens para Windows](https://github.com/Ryrden/templens-releases/releases/latest/download/TempLens-win-x64.zip)

[Conheça o site: templens.ryansouza.dev](https://templens.ryansouza.dev)

</div>
