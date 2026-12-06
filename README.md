# Faceless Growth Lab

Skill para ChatGPT, Work e Codex que transforma uma oportunidade de negócio digital faceless em diagnóstico, oferta, prospecção, experimento ou decisão de portfólio. Pode ser usada em português com material comercial no idioma do público.

## Comece por aqui

**Garimpe um assunto** se você quer pesquisar um tema, descobrir oportunidades, encontrar ângulos de conteúdo ou embasar copy. Quando a finalidade estiver ambígua, o Work começa por ela e faz no máximo duas perguntas iniciais. Se já houver contexto suficiente, começa a pesquisa.

**Me guie** se você quer encontrar uma ideia, avaliar uma ideia inicial ou ver um exemplo. Você pode dizer “ainda não sei”. O primeiro resultado é uma ideia em uma frase, a principal dúvida e uma ação de até 20 minutos.

**Organize o que eu já tenho** se você já tem notas, links, transcrições ou planilhas. A skill devolve fichas por ideia, preserva a origem das informações e sugere um teste quando houver base.

> Me guie. Nunca usei IA para isso, tenho 20 minutos e quero ver um exemplo primeiro.

> Organize o que eu já tenho. Vou colar minhas notas e uma transcrição. Agrupe duplicatas, mostre a origem de cada informação e sugira o menor teste privado de US$0.

[Histórico de mudanças](CHANGELOG.md) · [Avaliação e casos de teste](avaliacao-entrada.md)

## Origem e créditos

Paulo Demestri ([@demestripaulo](https://github.com/demestripaulo)) idealizou esta adaptação para o ecossistema ChatGPT, Work e Codex após acessar o repositório original e examinar seus arquivos. O ponto de partida foi o pacote de skills para Claude criado por **Roman Knox**. A adaptação reorganiza o diagnóstico, a oferta e a prospecção em um fluxo de trabalho do Faceless Ideas Lab e acrescenta sprints, scoring e revisão de experimentos. [Repositório original](https://github.com/rediumvex/hormozi-sales-cold-outreach-claude) · [Artigo que apresentou o pacote](https://gabriel-conteudos.vercel.app/c/hormozi)

O aviso de copyright e os termos MIT do pacote original estão preservados em [ROMAN_KNOX_MIT.txt](ROMAN_KNOX_MIT.txt). Esse aviso aplica-se ao material de origem abrangido pela licença. Os materiais próprios da adaptação não recebem licença aberta adicional neste repositório. Os nomes e métodos de terceiros são referências metodológicas. O projeto é independente e sem afiliação com os autores ou plataformas mencionados.

## Instalação e uso

### ChatGPT e Work

1. Se a skill já aparecer no seu seletor, selecione **@faceless-growth-lab** no chat.
2. Se quiser instalar uma cópia em outro workspace e o recurso estiver disponível, baixe o repositório como ZIP pelo botão **Code → Download ZIP**, mantendo `SKILL.md` e os Markdown de referência juntos. No ChatGPT, abra **Plugins → Skills → Add → Upload from your computer** e selecione o arquivo.
3. Em um chat ou projeto sem instalação de skills, anexe [SKILL.md](SKILL.md) e as referências listadas abaixo. Diga ao ChatGPT para aplicar o fluxo desejado usando esses arquivos. Se houver resultados anteriores, anexe também o último registro do experimento.
4. Escolha uma das entradas acima ou peça diretamente um fluxo. Compartilhe as informações que já tiver. [Skills no ChatGPT](https://help.openai.com/en/articles/20001066-skills-in-chatgpt) · [Projetos no ChatGPT](https://help.openai.com/en/articles/10169521-projects-in-chatgpt)

### Codex

1. Clone este repositório em `.agents/skills/faceless-growth-lab` na raiz do projeto onde vai usá-lo. Para uso pessoal em vários projetos, clone em `~/.agents/skills/faceless-growth-lab`. Se baixou o ZIP pelo GitHub, extraia o conteúdo para a pasta `faceless-growth-lab` nesse mesmo local.
2. Abra o projeto no Codex. Selecione `$faceless-growth-lab` ou localize a skill com `/skills` na CLI.
3. Aponte para arquivos pertinentes, como entrevistas anonimizadas ou uma planilha de resultados, e especifique a decisão que deseja tomar. [Documentação de skills](https://developers.openai.com/codex/skills)

**Prompt inicial**

> Use o Faceless Growth Lab no modo SPRINT. Quero testar um kit de orçamento para pequenas empresas de limpeza nos EUA. Proponha um teste privado de US$0, com critérios de decisão definidos antes da coleta. Escreva o convite e a oferta em inglês. Use dados demonstrativos para os exemplos.

**Exemplo para decidir entre app e e-book**

> Use GARIMPAR. Já estou pesquisando [assunto] e quero decidir se vale criar um app, um e-book ou testar antes em outro formato. Leia primeiro [arquivos ou links]. Meu público é [público] em [mercado], com orçamento [valor]. Separe o que as fontes confirmam do que ainda é hipótese. Compare os formatos e proponha o menor teste privado que pode mudar a decisão. Pergunte apenas o que for decisivo.

[Como GARIMPAR funciona](garimpar.md) · [Cenários de verificação](avaliacao-garimpar.md)

## Fluxos e entregas

| Fluxo | Entrada | Passos | Entrega |
|---|---|---|---|
| **COMEÇAR** | Pedido vago, ideia inicial ou pedido de exemplo | Fazer uma pergunta por vez e dar um exemplo quando pedido | Uma ideia, uma dúvida e uma ação de até 20 minutos |
| **ORGANIZAR IDEIAS** | Notas, links, áudio disponível, planilhas ou registros | Agrupar, identificar fontes e avaliar evidência e cobertura | Fichas por ideia e, quando couber, um sprint sugerido |
| **GARIMPAR** | Assunto, link, pergunta ou pesquisa existente | Esclarecer a finalidade quando faltar, buscar evidência e aplicar o recorte | Síntese, oportunidade, ângulos de conteúdo, copy ou comparação de produto |
| **DIAGNÓSTICO** | Meta, fase, canal, tentativas e dados | Localizar o gargalo, formular uma explicação concorrente, escolher a evidência que falta | Prioridades e o próximo teste |
| **OFERTA** | Público, dor, alternativa, entrega, preço e provas | Avaliar resultado, confiança, tempo e esforço, ligar objeções às entregas, verificar alegações e margem | Oferta, headline, CTA, termos e hipótese a testar |
| **PROSPECÇÃO** | Segmento, canal, relação, objetivo e tentativas | Diagnosticar baixa entrega ou resposta, escolher abordagem pertinente, definir CTA e parada | Rascunho no idioma do público e métrica com denominador |
| **SPRINT** | Hipótese, segmento, tempo, orçamento e decisão | Combinar os módulos relevantes, escolher o menor teste, fixar amostra, prazo, limiares e condição de pausa | Plano de teste, copy quando pedida e registro do experimento |
| **REVISÃO** | Registro, dados coletados e critérios anteriores | Conferir amostra, limites e economia, apontar lacunas, aplicar os critérios registrados | Recomendação de continuar, ajustar ou pausar e estado proposto |

### Como o fluxo opera

1. **Recupera o contexto.** Usa briefing e registro anteriores quando disponíveis, conservando IDs e decisões. Se uma lacuna alterar materialmente a análise, pede o dado específico ou apresenta cenários condicionais.
2. **Identifica a qualidade da evidência.** Marca observações verificadas, relatos, hipóteses e dados ausentes. Para taxas, informa numerador, denominador e período. Em comparação EN/PT/ES, registra idioma, mercado e canal.
3. **Prepara o trabalho.** Roteia para o módulo pedido e usa os demais quando forem necessários à decisão. O fluxo de oferta está descrito na própria skill e nas referências, sem depender de comandos do Claude.
4. **Define a decisão do experimento.** Registra hipótese, público, variável, amostra, orçamento, métricas e critérios. Mantém scoring de oportunidade separado de desempenho real.
5. **Registra e retoma.** Atualiza o mesmo ID em rodadas do mesmo experimento. Usa o registro para continuar em outra conversa ou ambiente. Materiais de campanha ficam em rascunho privado até autorização para envio, publicação, gasto ou criação de contas.

## Arquivos

| Arquivo | Função |
|---|---|
| [SKILL.md](SKILL.md) | Gatilhos, seleção de fluxo e instrução principal |
| [entrada.md](entrada.md) | Roteiros para começar e organizar materiais com fontes |
| [garimpar.md](garimpar.md) | Busca orientada por objetivo e comparação de produtos, como app ou e-book |
| [diagnostico.md](diagnostico.md) | Fases operacionais, sintomas e métodos de diagnóstico |
| [oferta.md](oferta.md) | Equação de valor, objeções, preço, garantias, copy e contribuição |
| [prospeccao.md](prospeccao.md) | Oito abordagens, rascunhos, canais, cadência e métricas |
| [registro.md](registro.md) | Scoring ponderado, critérios de experimentos e estados do portfólio |
| [Sprint demonstrativo](sprint-privado.md) | Exemplo com dados fictícios e critérios de decisão já definidos |
