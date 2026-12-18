# Contexto para a sessão local: subir anúncio da Lovestyle pelo Performads

> Leia este arquivo inteiro antes de começar. Ele resume o que já foi feito e descoberto numa sessão anterior, na nuvem, e traz o **Playbook de Performance Ads da Rema Digital** completo (Parte 2). A skill `skills/subir-anuncio-performads/SKILL.md` deste repositório é a versão operacional do Playbook. Siga as duas.

---

## Parte 1: o que já sabemos

### Objetivo
Subir **1 anúncio** na conta da **Lovestyle** pelo **ADS Copilot do Performads** (`https://performads.pages.dev/ads-copilot/create`), usando o navegador (extensão Claude no Chrome), seguindo o Playbook.

### Duas formas de subir campanha
1. **Direto pelo conector da Meta (MCP)**: mais rápido, sem navegador. Só funciona nas contas em que o conector já está liberado. Algumas contas ainda não estão disponíveis para acesso direto pelo MCP da Meta.
2. **Pelo Performance Ads (ADS Copilot)**, no navegador: serve para qualquer conta, inclusive as que já têm o MCP direto. É justamente a opção viável quando a conta ainda não está liberada no MCP, como no caso da **Lovestyle**.

### Tarefa em andamento: funil Quiz da Rema (pasta "teste funil")
Pedido do Renan: subir 3 campanhas na conta **Ca 01 Rema** (`1689359162395061`), que é liberada no conector da Meta e pode ser publicada direto pelo MCP.
- **Página:** Rema Aceleradora de Ecommerce (`1068838699656232`), termos de lead aceitos.
- **Pixel:** Rema Aceleradora de Ecommerce (`1079336298146320`), ativo.
- **Padrão de nome:** `dd.mm_H1_cbom_lead_QUIZ_..._(teste-funil)` + H2. Tudo em PAUSED.
- **Topo 1:** vídeos "topo filtrando". **Topo 2:** vídeos "topo filtrando B-roll" (confirmar). **Remarketing:** público novo.
- **Público do remarketing:** quem viu 50% ou mais de cada vídeo do Topo filtrando (sem os de B-roll) **OU** quem acessou o link do quiz (público de site pelo pixel, 30 dias). Sugestão: excluir quem já virou lead.
  - O MCP da Meta **não cria** público de visualização de vídeo. Publicar o topo primeiro, passar a lista de vídeos ao Renan, ele cria no Gerenciador, e depois ligar no remarketing.
- **Pendências para fechar o brief:** criativos da pasta e a divisão por campanha; link do quiz (+UTM); copy (ou usar a skill copywriter-senior); orçamento diário de cada campanha; se "campanha de geração de leads" é o objetivo das 3 ou uma 4ª campanha; confirmação Topo 1 = filtrando e Topo 2 = B-roll.
- **Atenção:** nos últimos 90 dias as campanhas de lead registraram só 1 lead pelo pixel. Conferir se o evento Lead dispara no fim do quiz antes de pôr verba.
- **Fluxo:** montar o brief, o Renan aprova, publicar em PAUSED (H1+H2), registrar os IDs, criar os públicos.

### Skills disponíveis
- `relatorio-performads`: **só leitura**. Puxa relatório e performance no Performads. Não serve para publicar.
- `subir-anuncio-performads` (criada a partir do Playbook): publicação pelo ADS Copilot. Está em `skills/subir-anuncio-performads/`, com um `.zip` ao lado para importar em Configurações → Skills.
- `copywriter-senior`: para escrever a copy se ela ainda não existir. Pergunta o que falta e não preenche nada por suposição.

### Arquivos e Drive
- Anexos do chat e arquivos baixados na sessão na nuvem **não** vêm junto. Baixe os criativos do Google Drive de novo na sessão local, pelo conector do Drive ou pelo Google Drive para desktop.
- Coloque os criativos numa **pasta sem espaço no nome** (ex.: `~/Ads/lovestyle_criativos/`). Espaço no nome da pasta quebra o upload.
- O PDF original do Playbook está em `docs/Playbook_de_Performance_Ads_Rema_Digital.pdf`.

### O que ainda falta (pedir ao usuário antes de publicar)
Briefing do anúncio da Lovestyle, para o aprovador (Renan) confirmar:

| Campo | Valor |
|---|---|
| Produto / linha | ? |
| Estratégia (público frio ou remarketing) | ? |
| Template de estrutura | ? |
| Nome da campanha H1 | `dd-mm-aa-cbo_m_topo_purchase-(oferta)-(teste1)-[rema]` (ajustar) |
| Texto principal | ? |
| Headline | ? |
| Descrição | ? |
| CTA | ? |
| URL final (com UTM) | ? |
| Criativo (arquivo, imagem ou vídeo, Pro/Provador/UGC) | ? |
| Tipo | Simples ou Mídia flexível · 1 anúncio (padrão) |

### Roteiro da sessão local
1. Confirmar que a extensão Claude no Chrome está ativa e que o usuário está logado no Performads.
2. Montar o briefing acima e pedir aprovação, a menos que venha um "sinal verde" explícito.
3. Baixar o criativo do Drive para uma pasta sem espaço no nome.
4. ADS Copilot: **Cliente (Lovestyle) → Template → Template de Copy → Criativos & Revisão**.
5. Manter **H2 marcada**, revisar o Resumo e o Checklist de Validação, clicar em **"Publicar em PAUSED"**.
6. Copiar **todos os IDs da H1 e da H2** antes de fechar a tela de sucesso e registrar num arquivo de controle (ex.: `controle_ids.csv`).
7. Entregar o relatório interno com os IDs para o Renan e a mensagem de WhatsApp para o cliente, **sem mencionar que está pausado**.
8. **Nunca ativar** campanhas. A ativação é do aprovador, no Gerenciador de Anúncios.

---

## Parte 2: Playbook de Performance Ads da Rema Digital (íntegra)

*Autor: Renan · 13/12/2026*

### Visão geral
Playbook operacional da Rema Digital para publicar e otimizar campanhas de tráfego pago (Meta Ads) pelo ADS Copilot (performads.pages.dev). Foi pensado para ser seguido tanto por gestores de tráfego humanos quanto por agentes de IA. Objetivo: padronizar como uma campanha nasce, do briefing aprovado até a publicação na Meta, garantindo consistência mesmo quando quem executa muda.

Princípio central da Rema Digital: é implementadora, não mentora. "A gente não ensina, a gente faz". Este playbook existe para que a execução seja replicável e correta, independente de quem aperta o botão.

**Papéis**
- **Gestor de tráfego (humano ou agente de IA):** monta a estrutura de campanha a partir do material (criativos + copy), publica sempre em PAUSED, documenta os IDs e reporta ao aprovador e ao cliente.
- **Aprovador (Renan ou quem ele delegar):** revisa o briefing campanha a campanha antes da publicação em lote, e revisa as campanhas no Gerenciador de Anúncios antes de ativar qualquer uma.

### Estrutura padrão de campanha
Toda campanha nasce em par:
- **H1 (Principal):** a estrutura "oficial", com o nome padrão do template (ex.: `dd-mm-aa-cbo_m_topo_purchase-(oferta)-(teste1)-[rema]`).
- **H2 (Duplicada):** cópia idêntica da H1, com prefixo `h2_`, publicada junto para teste e redundância de veiculação.

Toda campanha é publicada em status **PAUSED**, sem exceção. Essa convenção interna da Rema Digital permite a revisão final (orçamento, segmentação, criativo) antes de começar a gastar, e nunca é comunicada ao cliente como parte do andamento da campanha (ver a seção de relatório). Como ativar H1 e H2 juntas pode dobrar o investimento configurado, ativar sem revisar antes é o erro mais comum a evitar.

### Briefing e aprovação antes de publicar
Antes de publicar várias campanhas de uma vez, o briefing completo precisa estar montado e confirmado com o aprovador. Nunca publicar em lote direto, sem esse passo. O briefing é organizado campanha a campanha, como um gestor de tráfego apresentando ao superior, e contém para cada campanha:
- Produto / linha (ex.: Silvia Jeans, Antonella)
- Estratégia (público frio ou remarketing)
- Template usado
- Copy (texto principal, headline, descrição, CTA)
- URL final de destino
- Quantidade e identificação dos criativos (vídeos e imagens)

A publicação em lote só roda depois dessa confirmação. O passo só pode ser pulado com autorização explícita do aprovador para seguir direto ("sinal verde"), e mesmo assim documentar e reportar os IDs no final continua obrigatório.

### Publicação no ADS Copilot: passo a passo
Ferramenta: `performads.pages.dev/ads-copilot/create`. Fluxo em 4 etapas:
1. **Cliente:** selecionar o cliente e a conta de anúncio corretos.
2. **Template:** escolher o template de estrutura (campanha, conjunto e anúncio) já validado para aquele tipo de campanha.
3. **Template de Copy:** preencher ou confirmar texto principal, headline, descrição, CTA e URL final. A etapa avança sozinha quando esses campos estão completos.
4. **Criativos & Revisão:**
   - Tipo de criativo: Simples ou Mídia flexível; Imagem ou Vídeo.
   - Quantidade de anúncios: "1 anúncio (padrão)" para uma única peça, ou "Múltiplos anúncios (2–10)" quando há vários vídeos ou imagens testando ao mesmo tempo no mesmo conjunto.
   - Subir os criativos na zona de mídia.
   - Conferir as Variações de anúncio (Texto Principal, Headline, Descrição, CTA, URL Final).
   - Manter marcada a opção "Publicar também uma campanha duplicada (H2)". É o padrão, não a exceção.
   - Revisar o Resumo da Estrutura e o Checklist de Validação antes de publicar.
   - Clicar em "Publicar em PAUSED".

Depois de publicar, a tela de sucesso mostra os IDs de Campanha, Conjunto de Anúncios, Criativo(s) e Anúncio(s) da H1 e da H2. Copie e registre todos antes de fechar o diálogo.

### Classificação e quantidade de criativos
Os vídeos de anúncio se dividem em 3 tipos:
- **Pro:** vídeo bem produzido, filmado, que chama atenção, com takes de perto das peças (não é vídeo em POV).
- **Provador:** cliente ou modelo experimentando a peça e falando do caimento.
- **UGC:** estilo "conteúdo gerado pelo usuário", mais cru e autêntico.

Regra de quantidade: pedir 5 vídeos por campanha, sendo:
- Pelo menos 3 para público frio (topo). Objetivo: gerar desejo e curiosidade (ex.: colagem de fotos, Pro, UGC).
- O restante para remarketing. Objetivo: quebrar objeção e gerar urgência (ex.: UGC, provador falando do caimento, cupom).

### Método de funil de e-commerce
Funil padrão usado para medir e reportar performance:
- % carrinho = carrinho ÷ sessões totais
- % checkout = pedidos totais ÷ carrinho
- % pagos = pedidos pagos ÷ pedidos totais
- Conversão real = produto dos três percentuais acima

Definições importantes:
- "Sessões do anúncio" = sessões com origem Facebook/CPC no Google Analytics, via UTM. Nunca "orgânico", porque o orgânico se mistura com tráfego vindo do anúncio (ex.: cliques que chegam pelo Linktree).
- ROAS de mídia = faturamento do Meta Ads (Facebook) ÷ investimento. Não é estimado pela conversão ou pelo ticket médio do site, porque a mídia tem conversão e ticket médio próprios.
- ROAS geral = faturamento pago total ÷ investimento.
- Custo por sessão total = investimento ÷ sessões totais.
- Toda análise compara duas situações (ex.: semana atual e semana anterior) para identificar o que melhorou ou piorou. Nunca um número isolado, sem comparação.

### Padrões de edição de vídeo
- Tela dividida com o rosto do cliente na metade de cima: a legenda fica logo acima da linha divisória, abaixo do queixo, sem cobrir o rosto. Com o rosto na metade de baixo, a legenda fica logo abaixo da linha divisória, quase colada ao centro.
- Tags de destaque em estilo "adesivo" empilhado (caixas brancas, amarelas ou azuis). Nunca em régua ou banner no topo, e nunca com cara de "feito por IA" (ex.: fundo azul-escuro genérico).
- Em cenas de B-roll (metade de baixo mostrando tabela ou prints), a legenda fica embaixo.
- Preservar a luz e a aparência original do vídeo gravado no celular (iPhone, HDR). Nunca clarear nem estourar a imagem. O resultado é sempre comparado com o original no celular.
- Nunca mexer em clipes de terceiros que já estão bons (ex.: depoimento de cliente). Editar só o que precisa.
- Todo projeto entregue pelo editor de vídeo passa por um revisor (subagente) antes de ir para a aprovação final.

### Processo de copywriting
O copywriter (humano ou IA) atua como copywriter sênior: antes de escrever qualquer peça, levanta com o solicitante tudo o que falta de informação, e nunca preenche lacunas por suposição. Isso vale para anúncios, roteiros falados, landing pages, e-mail e WhatsApp.

Regras de marca por cliente (exemplo, Paola Giacomelli): marca sofisticada, copy institucional curta, com pouco emoji, focada no valor e na qualidade da peça. Evitar tom de "oferta" e desconto agressivo. Um cupom de primeira compra pode aparecer como diferencial, nunca como promoção.

### Relatório diário de otimização para o cliente
Template padrão, pronto para WhatsApp:

```
Fala, gente! Vamos às otimizações de hoje. 👇

⚙️ Otimizações do Dia | [Cliente]

[Bloco de ação, ex.: "Ajuste de campanhas e orçamento" ou "Novo teste de criativos | [linha de produto]"]
→ [o que foi feito, em linguagem leiga]
→ Impacto esperado: [o que isso deve gerar]

🎯 Próximos passos
→ [o que será acompanhado/ajustado a seguir]

Bora vender! 🚀
```

Regras de conteúdo (valem também para agentes de IA que gerarem o relatório):
- Linguagem sempre acessível a um leigo. Evitar jargão técnico e de marketing (ex.: trocar "topo/fundo de funil" por quem é o público: "quem ainda não conhece a marca" / "quem já demonstrou interesse").
- Nunca mencionar detalhes operacionais internos da Rema Digital, como o fato de as campanhas nascerem pausadas para revisão. Isso é organização interna e não interessa ao cliente.
- O relatório é gerado automaticamente ao final de qualquer trabalho de publicação ou otimização, sempre didático e agregando valor.

### Armadilhas técnicas conhecidas
- **Espaço em nome de pasta quebra o upload:** um caminho com espaço sobrando no nome da pasta (ex.: `Ads Antonella /compressed/`) pode ser rejeitado pela ferramenta de upload, mesmo que o arquivo exista e funcione em outros comandos. Solução: copiar os arquivos para uma pasta nova sem espaço no nome antes de subir.
- **Publicação lenta:** ao publicar campanhas com muitos anúncios (ex.: 5 vídeos), a Meta pode demorar mais que o normal e mostrar um aviso do tipo "não repita a solicitação". Nesse caso, esperar. Nunca clicar de novo nem tentar republicar.
- **Limite de uso ou créditos:** uma sessão pode esgotar o limite de uso no meio de uma tarefa longa (erro de rate limit ou de créditos). Nesse caso: avisar o responsável, agendar uma retomada automática para quando o limite resetar e documentar exatamente onde a tarefa parou, para retomar sem perder contexto.
- **Registro de IDs:** registrar os IDs (Campanha, Conjunto de Anúncios, Criativo, Anúncio) de cada publicação num arquivo de controle à medida que são gerados. Nunca confiar em lembrar depois, principalmente em publicações em lote.

### Checklist mestre de publicação
1. Confirmar o briefing campanha a campanha com o aprovador (produto, estratégia, template, copy, URL), a menos que haja autorização explícita para pular essa etapa.
2. Conferir que os criativos seguem a classificação e a quantidade certas (Pro/Provador/UGC; pelo menos 3 para público frio, o restante para remarketing) e os padrões de edição de vídeo.
3. No ADS Copilot: Cliente → Template → Template de Copy → Criativos & Revisão.
4. Escolher o tipo e a quantidade de criativo corretos (1 anúncio ou múltiplos anúncios).
5. Subir os criativos (atenção a nomes de pasta com espaço).
6. Manter marcada a publicação da campanha duplicada (H2).
7. Revisar o Resumo da Estrutura e o Checklist de Validação da própria ferramenta.
8. Publicar em PAUSED.
9. Copiar e registrar todos os IDs (H1 e H2) antes de fechar o diálogo de sucesso.
10. Repetir para as próximas campanhas do lote, aguardando os avisos de publicação lenta sem repetir a ação.
11. Ao final do lote: montar e enviar o relatório ao cliente (formato da seção anterior, sem mencionar o status pausado) e, se for o caso, o relatório interno consolidado com todos os IDs para o aprovador.
