---
name: subir-anuncio-performads
description: Publica campanhas e anúncios de Meta Ads de um cliente da Rema Digital pelo ADS Copilot do Performads (performads.pages.dev/ads-copilot/create), usando a extensão Claude no Chrome. Use SEMPRE que o usuário pedir para "subir/publicar/criar um anúncio ou campanha da [cliente]", "subir os criativos da [cliente]", "publicar pelo Performads/ADS Copilot", ou quando a conta do cliente não estiver liberada no conector da Meta e a publicação tiver que ser feita pelo navegador. Segue o Playbook de Performance Ads da Rema Digital: briefing aprovado antes, par H1 + H2, sempre publicado em PAUSED, IDs registrados e relatório ao cliente. Não use para só puxar relatório/performance (isso é a skill relatorio-performads).
---

# Subir anúncio pelo ADS Copilot (Performads)

Esta skill é o passo a passo operacional do **Playbook de Performance Ads da Rema Digital** para publicar campanhas na Meta pelo ADS Copilot. Princípio da Rema: "a gente não ensina, a gente faz". A execução tem que sair igual, seja quem for que aperte o botão.

## 0. Pré-requisitos (checar antes de tudo)

1. **Navegador**: é preciso ter a extensão Claude no Chrome (ferramentas `mcp__claude-in-chrome__*`) ou o navegador do app desktop. Leia a skill `chrome-browser` (ou `built-in-browser`) antes do primeiro clique. Se nenhuma das duas estiver disponível (por exemplo, numa sessão na nuvem sem computador conectado), **pare** e avise o usuário: abrir uma sessão no app desktop com a extensão ativa. Não tente contornar.
2. **Login**: o usuário precisa estar logado em performads.pages.dev no Chrome. Se aparecer tela de login, peça para ele logar. Nunca digite senha.
3. **Material em mãos**: criativos (arquivos de vídeo ou imagem) acessíveis no computador do usuário e a copy definida. Se faltar copy, use a skill `copywriter-senior:copywriter-senior`. Ela pergunta o que falta, e nada é preenchido por suposição.

## 1. Briefing e aprovação (obrigatório antes de publicar)

Monte o briefing **campanha a campanha** e apresente ao aprovador (Renan ou quem ele delegar), como um gestor de tráfego apresentando ao superior. Para cada campanha:

| Campo | Exemplo |
|---|---|
| Cliente / conta de anúncio | Lovestyle — Ca Lovestyle 01 |
| Produto / linha | Silvia Jeans |
| Estratégia | Público frio (topo) ou remarketing |
| Template de estrutura | cbo_m_topo_purchase |
| Nome da campanha (H1) | `dd-mm-aa-cbo_m_topo_purchase-(oferta)-(teste1)-[rema]` |
| Texto principal | … |
| Headline | … |
| Descrição | … |
| CTA | Comprar agora |
| URL final (com UTM) | … |
| Criativos | quantidade + nome de cada arquivo + tipo (Pro / Provador / UGC) |
| Tipo de anúncio | Simples ou Mídia flexível · Imagem ou Vídeo · 1 anúncio ou múltiplos (2–10) |

**Só publique depois da confirmação.** A única exceção é uma autorização explícita do aprovador para seguir direto ("sinal verde"). Mesmo assim, registrar e reportar os IDs continua obrigatório.

### Conferência dos criativos
- Tipos: **Pro** (bem produzido, takes de perto, não é POV), **Provador** (modelo ou cliente experimentando e falando do caimento) e **UGC** (cru, autêntico).
- Por campanha, o padrão é 5 vídeos: **pelo menos 3 para público frio** (gerar desejo e curiosidade: colagem, Pro, UGC) e o restante para **remarketing** (quebrar objeção e gerar urgência: UGC, provador, cupom).
- Se o material fugir disso, sinalize no briefing. Não bloqueie por conta própria.

## 2. Publicação no ADS Copilot

Abra `https://performads.pages.dev/ads-copilot/create` numa aba nova. O fluxo tem 4 etapas:

1. **Cliente**: selecione o cliente e a conta de anúncio corretos. Confira o nome da conta antes de avançar.
2. **Template**: escolha o template de estrutura (campanha, conjunto e anúncio) já validado para aquele tipo de campanha, igual ao do briefing.
3. **Template de Copy**: preencha ou confirme o texto principal, a headline, a descrição, o CTA e a URL final. A etapa avança sozinha quando esses campos estão completos.
4. **Criativos & Revisão**:
   - Tipo de criativo: **Simples** ou **Mídia flexível**; **Imagem** ou **Vídeo**.
   - Quantidade: **"1 anúncio (padrão)"** para uma peça, ou **"Múltiplos anúncios (2–10)"** para vários criativos testando no mesmo conjunto.
   - Suba os criativos na zona de mídia. Se o navegador não conseguir anexar o arquivo, peça ao usuário para arrastar os arquivos.
   - Confira as **Variações de anúncio** (Texto Principal, Headline, Descrição, CTA, URL Final) contra o briefing aprovado, campo a campo.
   - Mantenha **marcado** "Publicar também uma campanha duplicada (H2)". É o padrão, não a exceção. A H2 é uma cópia idêntica da H1, com prefixo `h2_`.
   - Leia o **Resumo da Estrutura** e o **Checklist de Validação** da ferramenta. Se houver erro ou aviso, resolva ou reporte antes de publicar.
   - Clique em **"Publicar em PAUSED"**. Nunca publique ativo, sem exceção.

5. **Tela de sucesso**: copie **todos** os IDs (Campanha, Conjunto de Anúncios, Criativo(s) e Anúncio(s), da H1 e da H2) **antes de fechar o diálogo**.

## 3. Registro de IDs

Grave os IDs num arquivo de controle **à medida que são gerados**, sem deixar para lembrar depois. Formato sugerido (CSV ou planilha):

```
data,cliente,campanha_nome,versao,campaign_id,adset_id,creative_ids,ad_ids,status
13-12-26,Lovestyle,dd-mm-aa-cbo_m_topo_purchase-(oferta)-(teste1)-[rema],H1,...,...,...,...,PAUSED
13-12-26,Lovestyle,h2_dd-mm-aa-cbo_m_topo_purchase-(oferta)-(teste1)-[rema],H2,...,...,...,...,PAUSED
```

## 4. Armadilhas conhecidas

- **Espaço em nome de pasta quebra o upload** (ex.: `Ads Antonella /compressed/`): copie os arquivos para uma pasta nova sem espaço no nome antes de subir.
- **Publicação lenta** (vários anúncios, ex.: 5 vídeos): a Meta pode demorar e mostrar "não repita a solicitação". **Espere. Nunca clique de novo nem republique**, porque isso duplica campanhas.
- **Ativar H1 e H2 juntas dobra o investimento configurado.** Ativar sem revisão do aprovador é o erro mais comum. Esta skill nunca ativa campanha. A ativação é do aprovador, no Gerenciador de Anúncios.
- **Limite de uso no meio da tarefa**: avise o responsável, agende a retomada e documente exatamente onde parou (quais campanhas já têm IDs e quais faltam).

## 5. Fechamento

1. **Relatório interno para o aprovador**: lista de campanhas publicadas com todos os IDs H1/H2, o que ficou pendente e lembrete de que está tudo em PAUSED aguardando revisão no Gerenciador.
2. **Relatório para o cliente (WhatsApp)**: linguagem para leigo, sem jargão ("quem ainda não conhece a marca" / "quem já demonstrou interesse" no lugar de topo/fundo de funil). **Nunca mencione que as campanhas nascem pausadas** nem outros detalhes operacionais internos.

```
Fala, gente! Vamos às otimizações de hoje. 👇

⚙️ Otimizações do Dia | [Cliente]

[Bloco de ação, ex.: "Novo teste de criativos | [linha de produto]"]
→ [o que foi feito, em linguagem leiga]
→ Impacto esperado: [o que isso deve gerar]

🎯 Próximos passos
→ [o que será acompanhado/ajustado a seguir]

Bora vender! 🚀
```

## Checklist mestre

1. Briefing confirmado campanha a campanha (ou "sinal verde" explícito).
2. Criativos na classificação e quantidade certas.
3. ADS Copilot: Cliente → Template → Template de Copy → Criativos & Revisão.
4. Tipo e quantidade de criativo corretos.
5. Criativos enviados (atenção a pasta com espaço).
6. H2 marcada.
7. Resumo da Estrutura e Checklist de Validação revisados.
8. Publicado em PAUSED.
9. IDs H1 e H2 registrados antes de fechar o diálogo.
10. Próximas campanhas do lote, sem repetir clique em publicação lenta.
11. Relatório ao cliente (sem citar pausado) e relatório interno com IDs ao aprovador.
