# Merreca · instaladores
 
Aqui ficam os **instaladores do Merreca**, um app de finanças pessoais para Windows em que você conversa com a Merê e ela anota seus gastos por você.
 
> "Fico de olho nas suas merrecas, porque alguém tem que fazer isso." — Merê
 
**[⬇ Baixar a versão mais recente](https://github.com/Gabrielalima20/merreca-releases/releases/latest)**
 
---
 
## O que o Merreca faz
 
- **Você escreve, a Merê anota.** "Gastei 35 no almoço", "geladeira 2400 em 10x no cartão", "recebi 600 de freela". Ela entende e mostra tudo num boleto para você conferir antes de salvar.
- **Painel** com saldo, para onde foi o dinheiro, ritmo de gastos, gasto × previsto e fatura do cartão, por semana, mês, 3 meses ou ano.
- **Planilha:** exporta para o Excel ou atualiza a planilha que você já usa, sem mexer nas suas abas.
- **Lembrete:** se você quiser, o app abre sozinho quando o PC liga, só no dia de anotar.
- **Se atualiza sozinho** quando sai uma versão nova.
 
## Privacidade
 
A inteligência artificial do Merreca **roda no seu computador**. Seus gastos ficam num arquivo no seu PC e **não são enviados para nenhum servidor**.
 
O app só usa a internet para:
1. baixar o modelo de IA, uma vez, no primeiro uso;
2. procurar versões novas do próprio app, aqui neste repositório.
 
## Antes de instalar
 
- **Windows 10 ou 11, 64 bits.**
- **Uns 3 GB livres:** o modelo de IA tem cerca de 2,7 GB e é baixado no primeiro uso (dá para pausar e continuar depois).
- **Internet** no primeiro uso, para esse download.
- Em computadores mais simples, a Merê pode demorar alguns segundos para responder.
 
## Como instalar
 
1. Na [última versão](https://github.com/Gabrielalima20/merreca-releases/releases/latest), baixe o arquivo **`Merreca_X.Y.Z_x64-setup.exe`**. O `latest.json` é para a atualização automática, não precisa baixar.
2. Abra o instalador. Ele instala só para o seu usuário e não pede senha de administrador.
3. Abra o Merreca e siga a Merê: um cadastro rápido (dá para pular) e o download da IA.
 
### O Windows reclamou?
 
O instalador ainda **não tem assinatura de código da Microsoft**, que é um certificado pago. Por isso, o Windows pode desconfiar de um arquivo novo que pouca gente baixou:
 
- **"O Windows protegeu o computador"** (tela azul): clique em **Mais informações → Executar assim mesmo**.
- **O antivírus colocou o arquivo em quarentena:** é um falso positivo comum em apps novos sem assinatura. Se preferir conferir antes, envie o arquivo para o [VirusTotal](https://www.virustotal.com/).
 
Na dúvida, baixe sempre **daqui**, desta página de releases.
 
## Atualizações
 
A partir da versão **0.2.0**, quando sai uma versão nova, a Merê avisa no canto da tela. Clique em **Atualizar agora**: o Merreca baixa, instala e abre de novo sozinho.
 
Cada atualização é **assinada digitalmente**. O app confere a assinatura e recusa qualquer arquivo que tenha sido alterado.
 
Se você tem uma versão anterior à 0.2.0, instale a última versão por cima uma vez, à mão. Seus lançamentos continuam.
 
## Onde ficam os seus dados
 
```
%APPDATA%\com.gabrielalima.merreca-app\
```
 
Ali ficam os seus lançamentos, o cadastro e o modelo de IA. Para apagar tudo, desinstale o Merreca e apague essa pasta.
 
## Versões
 
| Versão | O que mudou |
|---|---|
| **0.3.0** | Gastos no cartão: "pago com", compras parceladas e fatura aberta no painel |
| **0.2.0** | Painel por semana, mês, 3 meses e ano · gasto fixo no chat · tela "Como funciona?" · atualização automática |
 
## Encontrou um problema?
 
Abra uma [issue](https://github.com/Gabrielalima20/merreca-releases/issues) contando o que você fez, o que esperava e o que aconteceu. Um print ajuda muito. **Não coloque valores ou dados pessoais no print.**
 
---
 
## Créditos e licenças
 
O instalador inclui componentes de terceiros, cada um com a sua licença (os textos completos ficam na pasta `licencas` da instalação):
 
- **llama.cpp** (MIT), que roda a IA no seu computador
- **LLVM OpenMP** (Apache 2.0 com exceções LLVM)
- **Modelo Qwen3.5-4B** (Apache 2.0), da Qwen/Alibaba Cloud, na versão GGUF do Unsloth; baixado no primeiro uso
- **Fontes Figtree, Fredoka e Patrick Hand** (SIL Open Font License 1.1)
- **Runtime do Microsoft Visual C++** (redistribuível da Microsoft)
 
As imagens dos personagens Merê e Pindinha foram geradas com IA (Gemini).
 
Feito por Gabriela Lima.
 
