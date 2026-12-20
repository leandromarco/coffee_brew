# App de extração acessível para balanças Acaia

Ideia de software do Leandro, para desenvolver com o Claude Code.

> **Nota sobre tecnologias:** este projeto vai seguir o fluxo do **Spec Kit** (constituição → especificação → plano → tarefas). Todas as tecnologias, bibliotecas e APIs citadas aqui (Kotlin, Jetpack Compose, Piper, sherpa-onnx, Gemini Nano, SoundPool, HDR etc.) são **apenas sugestões**. A escolha final deve ser feita na fase de plano, depois da constituição e da especificação, e não deve entrar na especificação como requisito.

## Objetivo

Um app Android para acompanhar extrações de espresso (e pesagens em geral) com as balanças Acaia, pensado para baixa visão, sem abrir mão de um visual bonito.

Motivação: o Acaia Brewmaster não tem modo escuro e é difícil de ler. O Beanconqueror tem modo escuro (desde a versão 8.4, ainda experimental), mas não foi pensado para baixa visão.

## Princípio de design

Acessibilidade e estética andam juntas. Não sacrificar acessibilidade pela beleza, e não tratar o visual como secundário: quem tem deficiência também merece um produto bonito.

Referência visual: o display da própria Acaia Lunar. Números enormes, brancos, sobre fundo preto, com cara de produto premium.

## Hardware

- Balanças: **Acaia Lunar (versão 2021)** e **Acaia Pearl**. As duas usam o mesmo protocolo Bluetooth, então uma implementação deve servir às duas.
- Celular Android com tela de pico de cerca de 5.000 nits.
- Máquinas usadas: Rocket R9 One, Gaggia Classic com PID, La Pavone e uma superautomática DeLonghi Magnifica S.

## Protocolo Bluetooth

- Não é oficialmente aberto. A Acaia tem um SDK só para parceiros.
- A engenharia reversa já existe e serve de referência:
  - **pyacaia** (Python): referência clara do protocolo.
  - **Beanconqueror** (TypeScript, Ionic/Capacitor, código aberto): implementação da Lunar e da Pearl no celular.
- A balança manda poucos pacotes por segundo, então desempenho não é problema.

## Stack (sugestão)

- **Kotlin + Jetpack Compose**, a linguagem oficial do Android. A escolha é pela integração com o sistema (TalkBack, síntese de voz, brilho, HDR), não por velocidade.
- Portar o protocolo do pyacaia para Kotlin.

## Funcionalidades principais

1. **Conectar** à Lunar ou à Pearl por Bluetooth e ler peso e timer em tempo real.
2. **Números gigantes** de peso e tempo, alto contraste, tema escuro caprichado. Tipografia grande como escolha de design, não como remendo.
3. **Feedback por voz** durante o shot, para não precisar olhar a tela. Exemplos: "dezoito gramas", "trinta segundos", "chegou no ponto". Alvos configuráveis (peso de saída, tempo).
4. **Gráfico de extração** em tempo real (peso e vazão), legível no modo escuro.
5. **Suporte a TalkBack** em toda a interface.

## Aviso antecipado ao despejar (essencial)

Ao despejar água (ou acompanhar um shot), o app precisa avisar **antes** de chegar no alvo, porque entre ouvir e reagir passa um tempo. Exemplo: alvo de 160 g de água no OXO Rapid Brewer.

- Calcular a vazão atual (g/s) e prever quando o alvo será atingido.
- Avisar com antecedência: o momento do aviso = alvo − (vazão × tempo de reação). Com isso, ao parar de despejar, o peso fica no alvo.
- Tempo de reação **configurável** (por exemplo, começando em ~1 s), e talvez calibrável com o uso.
- Considerar também a latência da própria balança e da fala (o tempo até a voz começar a sair).
- Falar a vazão durante o despejo, por exemplo: "seis gramas por segundo", para ajudar a dosar o ritmo.
- Opcional: avisos intermediários ("faltam vinte gramas") e um som ou vibração curta como alerta final, mais rápido que uma frase.

## Voz natural (nada robótica)

A voz tem que soar o mais humana possível. Como gerar voz neural de alta qualidade em tempo real no celular pode ser lento ou pesado, a ideia é **gerar os áudios antes** e só tocar os clipes:

- Pré-gerar, com um TTS neural de boa qualidade em português do Brasil, todas as falas que o app usa: números de gramas (por exemplo, de 0 a 1000, um clipe por número inteiro, para soar natural, como "cento e sessenta"), segundos, vazões ("seis gramas por segundo") e frases fixas ("pode parar", "faltam vinte gramas", "chegou no ponto").
- Pode ser gerado no computador ou num serviço na nuvem, uma vez só, e empacotado no app (ou baixado depois). Avaliar opções na nuvem e locais (como o Piper), e conferir a licença de uso da voz escolhida.
- Tocar os clipes com uma API de baixa latência (por exemplo, `SoundPool`, com os clipes já carregados na memória). Isso também ajuda na responsividade, porque não espera síntese.
- Evitar montar números picotados ("cento" + "e" + "sessenta"), que soa robótico. Preferir o clipe do número inteiro.
- Ordem das vozes, em três níveis:
  1. **Clipes pré-gerados** com a melhor voz possível. Usados nos números e nas frases fixas, inclusive nos avisos críticos de tempo, como o "pode parar" antes dos 160 g, porque tocam na hora.
  2. **TTS neural rodando no celular** para o que for dinâmico e não tiver clipe. Candidato: Piper, modelo leve com voz em português do Brasil, que roda no Android via sherpa-onnx. Avaliar também outros modelos locais bons em português.
  3. **TTS do próprio Android**, como última reserva, se o modelo local falhar ou não estiver disponível.

## Responsividade

Tudo tem que ser **responsivo**, com baixa latência do Bluetooth até a voz. A ideia é fazer café com precisão mesmo sem enxergar bem. Frases curtas, sintetizador de voz já carregado antes de começar, sem atraso na leitura dos pacotes.

## Métodos e receitas

- Cadastrar métodos de preparo (OXO Rapid Brewer, espresso nas máquinas, etc.).
- Cadastrar receitas próprias: dose de café, água total, etapas (por exemplo, pré-infusão e despejos) com alvo em gramas para cada uma.
- O app guia a receita etapa por etapa, com voz e aviso antecipado em cada alvo.

### Modo enxuto (sem "babá")

O Leandro sabe fazer café. O app não explica nada, só faz o que ele não consegue fazer bem com os olhos: **dizer os números e marcar o ritmo**.

- Falas mínimas, por exemplo: "cento e quarenta... para".
- Na troca de etapa, só um bipe, e a balança tara sozinha quando faz sentido (por exemplo, ao trocar de recipiente).
- A receita é só uma lista de alvos e pausas, sem narração.

### Pausas automáticas

- O app detecta sozinho quando o despejo parou (o peso estabiliza).
- A partir daí, conta a pausa da receita (por exemplo, 10 segundos) e fala só "vai".
- No despejo seguinte, avisa antes do alvo daquela etapa, como sempre. Funciona como um metrônomo para o coado.

### Exemplos de receita

- **OXO Rapid Brewer:** 20 g de café, 160 g de água no OXO; depois, em outro recipiente, 140 g de água de bypass (300 g no total). O app avisa antes dos 160, bipa para trocar de recipiente, tara e avisa antes dos 140.
- **V60, no estilo da receita do James Hoffmann:** pré-infusão com cerca do dobro do peso do café em água (com 20 g de café, a referência é 40 g, mas o Leandro costuma usar 50 g). Depois da pré-infusão, espera de **45 segundos**, mais longa que as outras. Em seguida, despejos iguais, com intervalos iguais entre eles: cada despejo leva **10 segundos** e a pausa seguinte também dura **10 segundos**. O app conta cada pausa e fala "vai" na hora de voltar.

### Duração do despejo e vazão-alvo

- Cada etapa pode ter, além do peso-alvo, uma **duração de despejo** (por exemplo, 50 g em 10 s).
- Com isso, o app calcula a vazão-alvo (no exemplo, 5 g/s) e compara com a vazão real.
- Feedback curto e só quando precisar: "mais devagar" ou "mais rápido", **uma vez só por despejo**, sem repetir. Nada de narração contínua.
- O aviso antecipado do alvo continua valendo: ele avisa antes de chegar no peso, descontando o tempo de reação.
### Dois modos de aviso sonoro

1. **Modo falado:** sem bipes. O app só fala o necessário: o aviso antes do alvo, "vai" depois da pausa e, se precisar, "mais devagar" ou "mais rápido". Para quando tem mais gente por perto e o som contínuo incomoda.
   - **Sem insistência:** "mais devagar" ou "mais rápido" é dito **uma vez só** por despejo. Se o ritmo continuar fora, o app não repete.
2. **Modo sensor de estacionamento:** bipes que ficam mais rápidos conforme o peso se aproxima do alvo, como o sensor de ré de carro, até virar um som contínuo na hora de parar. Dá a noção de distância sem precisar de palavras.

- **Nas configurações:** o modo padrão de aviso e a escolha da voz (clipes pré-gerados, Piper/modelo local ou voz do Google/Android).
- **Na tela de preparo:** troca rápida de modo, num toque, sem entrar em menu (e, se der, por comando de voz). Útil quando alguém chega no meio do preparo.
- O app lembra o último modo usado.

### Pausas por etapa

- Cada etapa tem a sua própria pausa. A pré-infusão pode ter 45 segundos e os despejos seguintes, um intervalo menor e igual entre si.
- Configurável se a pausa conta a partir do fim do despejo (quando o peso estabiliza) ou do começo da etapa, porque cada receita define isso de um jeito.
- Atalho para receitas assim: "N despejos iguais" divide a água restante em partes iguais, todos com o mesmo intervalo.

### Cadastro de receitas por voz

- O Leandro fala a receita de forma natural, por exemplo: "V60, 15 de café, pré-infusão de 30 gramas, depois cinco despejos de 50, com 10 segundos de pausa".
- O app transcreve a fala e passa o texto para um modelo de linguagem, que transforma em uma lista estruturada de etapas (alvos em gramas, pausas, troca de recipiente).
- Opções de modelo: um no próprio celular (como o Gemini Nano, onde houver suporte) ou a API do Claude.
- O app confirma curto, por exemplo: "Cinco despejos de 50, pausa de 10. Salvo." Se estiver errado, ele corrige falando.
- É uma tentativa: se funcionar bem, ótimo. O cadastro manual na tela continua existindo.

### Ideia para depois: servidor MCP

O app pode expor um servidor MCP (há SDK de MCP em Kotlin) com ferramentas como "criar receita", "listar métodos" e "iniciar preparo". O obstáculo: o app do Claude no celular só conversa com servidores MCP remotos, não com um rodando no próprio aparelho. Então ficaria para depois, talvez exposto pelo servidor de casa.

### Ilustrações dos métodos

- Cada método tem uma **figura bonita** (OXO Rapid Brewer, espresso, etc.), no mesmo estilo visual do app.
- **Fundo transparente**, para encaixar bem no tema escuro.
- De preferência vetorial (SVG ou Vector Drawable do Android), para ficar nítida em qualquer tamanho.
- Traço e contraste pensados para baixa visão: formas simples e bem marcadas, que se leiam bem sobre fundo preto.
- Usar ilustrações originais ou com licença adequada, sem copiar imagens de fabricantes.

## Brilho máximo durante a extração

Enquanto estiver extraindo, usar o máximo do display:

- Nível simples: forçar o brilho da janela no máximo só nessa tela (`WindowManager.LayoutParams.screenBrightness = 1f`).
- Nível avançado: pedir modo de cor HDR para a janela (Android 14 em diante) e desenhar só os números de peso e tempo acima do branco normal, como num vídeo HDR, com o resto da tela escuro.
- O pico de 5.000 nits vale para área pequena e por pouco tempo, o que combina com destacar só os números.
- Ter um **ajuste de intensidade**. Para o Leandro, um pouco de "estouro" no branco ajuda, porque o número fica mais grosso. O ponto ideal é o mais forte em que ainda dá para distinguir um 6 de um 8.

## Possível extra

- Modo de pesagem de minerais para água de café (kit Lotus), com alvo em gramas e aviso por voz ao chegar. Exemplo da receita atual para o reservatório de 1,8 L: 0,32 g de magnésio e 1,7 g de sódio. A Lunar é precisa até 0,1 g, então o app deve trabalhar nessa resolução.
