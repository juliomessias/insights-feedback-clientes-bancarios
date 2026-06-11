# Exemplo de análise

Esta demonstração aplica a lógica do prompt à base sintética com 18 registros.
Os resultados abaixo não representam clientes ou indicadores de uma
instituição real.

## 1. Qualidade dos dados

- Registros recebidos: **18**.
- Registros válidos: **18**.
- IDs duplicados: **0**.
- Campos obrigatórios vazios: **0**.
- Notas fora da faixa de 1 a 5: **0**.
- Datas inválidas: **0**.

## 2. Resumo executivo

A amostra contém 18 feedbacks sintéticos registrados entre 2 e 19 de maio de
2026. Dez registros são negativos, seis positivos e dois mistos. Os sinais de
maior gravidade envolvem Pix pendente, compra não reconhecida e possível
duplicidade na fatura. Estabilidade e acesso ao aplicativo também aparecem em
quatro registros. Os elogios destacam clareza, cordialidade e resolução no
primeiro contato.

## 3. Distribuição geral

### Sentimento

| Categoria | Quantidade | Percentual | Denominador |
| --- | ---: | ---: | ---: |
| Negativo | 10 | 55,6% | 18 |
| Positivo | 6 | 33,3% | 18 |
| Misto | 2 | 11,1% | 18 |
| Neutro | 0 | 0% | 18 |

### Urgência

| Categoria | Quantidade | Percentual | Denominador |
| --- | ---: | ---: | ---: |
| Crítica | 3 | 16,7% | 18 |
| Alta | 5 | 27,8% | 18 |
| Média | 4 | 22,2% | 18 |
| Baixa | 6 | 33,3% | 18 |

## 4. Temas e ações

| Tema | Produto ou canal | Sentimento predominante | Maior urgência | Qtd. | IDs | Evidência observada | Hipótese para investigação | Ação sugerida | Área sugerida | Confiança |
| --- | --- | --- | --- | ---: | --- | --- | --- | --- | --- | --- |
| Integridade e tratamento de transações | Pix e Cartão | Negativo | Crítica | 3 | F002, F008, F014 | Há relatos de Pix pendente com débito, compra não reconhecida e possível duplicidade em fatura | Verificar eventos transacionais e fluxos de contestação; os comentários não comprovam causa raiz | Priorizar triagem dos três casos e revisar alertas e comunicação de status | Operações, Pagamentos, Cartões e Risco | Alta |
| Estabilidade e acesso ao aplicativo | Aplicativo e Acesso | Negativo | Alta | 4 | F001, F003, F012, F017 | Fechamento, bloqueio biométrico, lentidão e atraso de notificações aparecem na amostra | Investigar se os eventos estão ligados a versões, dispositivos ou horários específicos | Correlacionar logs técnicos com data, versão e jornada afetada | Engenharia Mobile e SRE | Alta |
| Jornada Pix | Pix | Negativo | Crítica | 4 | F002, F007, F009, F015 | Três registros indicam atrito; um elogia a orientação recebida na agência | Pode haver diferença de clareza e resolução entre canal presencial e aplicativo | Revisar mensagens de erro, status da transação e acesso ao comprovante | Produto Pix e UX | Alta |
| Escalonamento do chat | Chat | Negativo | Alta | 3 | F005, F010, F016 | Dois registros relatam demora ou repetição automática; um elogia atendimento humano | O ponto de atrito pode estar na passagem do bot para uma pessoa | Medir tempo de escalonamento e revisar critérios de transferência | Atendimento Digital | Alta |
| Experiências que funcionam bem | Conta, Crédito e Cartão | Positivo | Baixa | 5 | F004, F006, F011, F013, F016 | Há elogios à navegação, cartão virtual, simulação, resolução telefônica e cordialidade | Os elementos elogiados podem orientar padrões para outras jornadas | Preservar clareza, rapidez e resolução no primeiro contato | CX, Produto e Atendimento | Alta |

As categorias acima não são mutuamente exclusivas. Por exemplo, F002 faz parte
do tema de transações críticas e também da jornada Pix.

## 5. Sinais positivos

- **Clareza de interface:** a tela inicial facilitou a localização do saldo
  (F004).
- **Rapidez e funcionamento:** criação e uso do cartão virtual foram bem
  avaliados (F006).
- **Orientação clara:** o atendimento presencial ajudou no cadastro da chave
  Pix (F007).
- **Transparência:** a simulação de crédito apresentou parcelas e custo total
  de forma compreensível (F011).
- **Resolução no primeiro contato:** o atendimento telefônico resolveu um
  bloqueio (F013).
- **Cordialidade e solução:** o chat humano resolveu a dúvida apresentada
  (F016).

## 6. Três prioridades

1. **Triar os registros de urgência crítica.** F002, F008 e F014 envolvem
   possível impacto financeiro ou transação indevida.
2. **Investigar estabilidade e acesso ao aplicativo.** Quatro registros
   apontam falha, lentidão, bloqueio ou atraso em funções importantes.
3. **Melhorar o escalonamento do chat.** Dois dos três feedbacks do canal
   indicam dificuldade antes do atendimento humano, enquanto o caso resolvido
   mostra que a interação humana pode funcionar bem.

## 7. Limitações

- A base é sintética e possui apenas 18 registros.
- O período cobre 18 dias, sem comparação histórica.
- Não há versão do aplicativo, dispositivo, horário, região ou tempo de
  resolução.
- Não é possível estimar prevalência na população de clientes.
- Os comentários não comprovam causa raiz.
- A classificação de sentimento e urgência envolve interpretação e deve ser
  revisada por uma pessoa antes de orientar decisões de alto impacto.
