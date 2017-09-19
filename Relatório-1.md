### 2. PLANO DE MEDIÇÃO

#### 2. 1. Objetivos Estratégicos

Os Objetivos de medição são os a seguir :

- Garantir a Qualidade do código - Acompanhar a manutenibilidade do código produzido

A manutenibilidade de um software pode ser representada por várias métricas, porém existe um Índice de Manutenibilidade, que é um número composto por uma série de métricas não relacionadas sobre o sistema. Este índice é composto pela Complexidade de Halstead, Complexidade Ciclomática e Linhas de Código (LOC). (HEITLAGER, 2007).

A documentação feita através de comentários possui uma forte relação com a manutenção do código, pois segundo Heitlager o uso de linguagem natural ajuda a entender partes mais complexas do código, portanto um código bem documentado é consequentemente um codigo mais fácil de manter.

| Analisar | o código |
| :---: | :---: |
| Com o propósito de | garantir |
| Com respeito a | Manutenibilidade e qualidade |
| Sob o ponto de vista | dos membros do time de desenvolvimento |
| No contexto do | software desenvolvido na disciplina de GPP/MDS |

- Acompanhamento de Produtividade da equipe de desenvolvimento - Observar a  Proatividade  da equipe

Para Gold, os indicadores de produtividade traduzem em números, a situação da empresa num dado instante considerado, mostrando-a exatamente como ela está naquele instante.

A produtividade de um equipe reflete no desenvolvimento do  produto, então acompanhar a como a equipe de desenvolvimento está desempenhando seu trabalho se torna de grande importância para a realização do produto.

| Analisar | os membros da equipe de desenvolvimento |
| :---: | :---: |
| Com o propósito de | verificar |
| Com respeito a | contribuição e aprendizado |
| Sob o ponto de vista | dos membros do time de desenvolvimento |
| No contexto da | Das disciplina de GPP/MDS |

- Acompanhamento de planejamento - Observar o andamento segundo o planejamento

É importante que em sua respectiva metodologia sejam feitas as estimativas corretas sobre o trabalho realizado (TOMAYKO, 2004). Com isso tendo o devido acompanhamento da situação do andamento do projeto.

| Analisar | os dados planejados |
| :---: | :---: |
| Com o propósito de | melhorar |
| Com respeito a | precisão das estimativas feitas |
| Sob o ponto de vista | dos membros da equipe de desenvolvimento |
| No contexto da | Das disciplina de GPP/MDS |

####  2. 2. Abstraction Sheet

- Garantir a Qualidade do código - Acompanhar a manutenibilidade do código produzido

<table>
<tbody>
<tr>
<td>
<p>Fatores da qualidade</p>
</td>
<td>
<p>Fatores de Varia&ccedil;&atilde;o</p>
</td>
</tr>
<tr>
<td>
<ul>
<li>Qual a Complexidade de Halstead?</li>
<li>Qual a m&eacute;dia de Complexidade Ciclom&aacute;tica?</li>
<li>Qual a quantidade Linhas de C&oacute;digo (LOC)?</li>
</ul>
</td>
<td>
<ul>
<li>Complexidade de Halstead.</li>
<li>Complexidade Ciclom&aacute;tica.</li>
<li>Linhas de C&oacute;digo (LOC).</li>
</ul>
</td>
</tr>
<tr>
<td>
<p>Hip&oacute;teses de <em>Baselines</em></p>
</td>
<td>
<p>Impacto na hip&oacute;tese de<em> Baselines</em></p>
</td>
</tr>
<tr>
<td>
<ul>
<li>Alta Complexidade de Halstead no c&oacute;digo fonte.</li>
<li>Complexidade Ciclom&aacute;tica muito alta;</li>
<li>Grande n&uacute;mero de linhas de c&oacute;digo, para um &uacute;nico m&eacute;todo.</li>
</ul>
</td>
<td>
<ul>
<li>M&eacute;todos muito grande, aumentam a complexidade.</li>
<li>Alta complexidade, dificulta a realiza&ccedil;&atilde;o de testes, podendo gerar falhas.</li>
<li>Dif&iacute;cil manutenibilidade, torna mais dificultoso encontrar falhas.</li>
</ul>
</td>
</tr>
</tbody>
</table>

- Acompanhamento de Produtividade da equipe de desenvolvimento - Observar a Proatividade da equipe

<table>
<tbody>
<tr>
<td>
<p>Fatores da qualidade</p>
</td>
<td>
<p>Fatores de Varia&ccedil;&atilde;o</p>
</td>
</tr>
<tr>
<td>
<ul>
<li>Qual a m&eacute;dia de atividades executadas pela equipe?</li>
<li>Qual a quantidade de horas de trabalho?</li>
</ul>
</td>
<td>
<ul>
<li>Atividades realizadas.</li>
<li>Horas trabalhadas.</li>
</ul>
</td>
</tr>
<tr>
<td>
<p>Hip&oacute;teses de <em>Baselines</em></p>
</td>
<td>
<p>Impacto na hip&oacute;tese de <em>Baselines</em></p>
</td>
</tr>
<tr>
<td>
<ul>
<li>Baixa m&eacute;dia de atividades executadas.</li>
<li>Poucas horas de trabalho.</li>
</ul>
</td>
<td>
<ul>
<li>Quanto mais horas de trabalho, maior quantidade de atividades realizadas.</li>
<li>Quanto mais atividades executadas, maior produtividade da equipe.</li>
</ul>
</td>
</tr>
</tbody>
</table>

- Acompanhamento de planejamento - Observar o andamento segundo o planejamento

<table>
<tbody>
<tr>
<td>
<p>Fatores da qualidade</p>
</td>
<td>
<p>Fatores de Varia&ccedil;&atilde;o</p>
</td>
</tr>
<tr>
<td>
<ul>
<li>O quanto o projeto est&aacute; dentro do planejado?</li>
<li>As atividades planejadas est&atilde;o coesas com tempo estipulado?</li>
</ul>
</td>
<td>
<ul>
<li>Atividades do planejadas.</li>
<li>Evolu&ccedil;&atilde;o do projeto.</li>
</ul>
</td>
</tr>
<tr>
<td>
<p>Hip&oacute;teses de <em>Baselines</em></p>
</td>
<td>
<p>Impacto na hip&oacute;tese de <em>Baselines</em></p>
</td>
</tr>
<tr>
<td>
<ul>
<li>Projeto est&aacute; atrasado.</li>
<li>As atividades planejadas, requerem mais tempo do que est&aacute; previsto no planejamento.</li>
</ul>
</td>
<td>
<ul>
<li>Atividades mau planejadas, atrasam o progresso do projeto.</li>
<li>Projeto atrasado, demanda mais tempo para a entrega.</li>
</ul>
</td>
</tr>
</tbody>
</table>

### 2. 3. Questões
#### 2. 3. 1. Questões Manutenibilidade do sistema

- Quão manutenível é o código?
  - Tem como finalidade averiguar o quão simples é realizar manutenções no código em desenvolvimento.

- Qual a complexidade do sistema implementado?
  - Tem como meta examinar o quão complexo é o código em desenvolvimento.

#### 2. 3. 2. Questões de Documentação do sistema

- Qual nível de documentação do código?
  - Tem como objetivo verificar a quantidade de linhas de comentários presente no código.

#### 2. 3. 3. Questão de Produtividade da equipes

- Quanto os integrantes dominam as tecnologias utilizadas no projeto?
  - Tem como propósito visualizar quais os tecnologias devem possuir mais atenção no processo de aprendizagem.
- Qual a quantidade de _commits_ realizados pelos integrantes da equipe?
  - Tem como intenção verificar a produtividade dos integrantes baseado na quantidade de _commits_.
- Qual quantidade de horas trabalhadas pelos integrantes da equipe?
  - Tem como meta verificar a produtividade dos integrantes baseado nas horas de trabalho.

#### 2. 3. 4. Questão de Verificação de estimativas

- Quão corretas estão as estimativas levantadas?
  - Tem como objetivo verificar se as estimativas feitas pela equipe de gerenciamento são condizentes com o desempenho da equipe de desenvolvimento.

### 2. 4. Métricas
#### 2. 4. 1. **LOC por método**
<table>
<tbody>
<tr>
<td>
<p><strong>Objetivo</strong><strong>da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Melhorar a manutenibilidade do c&oacute;digo</p>
</td>
</tr>
<tr>
<td>
<p><strong>F&oacute;rmula</strong></p>
</td>
<td><br />
<p>LOC = SLOC - Coment&aacute;rios - String MultiLinha</p>
</td>
</tr>
<tr>
<td>
<p><strong>Escala da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Escala Absoluta.</p>
</td>
</tr>
<tr>
<td>
<p><strong>Coleta</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Allan Jefrey</p>
<p><strong>Periodicidade ou Evento</strong>: semanalmente</p>
<p><strong>Procedimentos</strong>:</p>
</td>
</tr>
<tr>
<td>
<p><strong>An&aacute;lise</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Allan Jefrey</p>
<p><strong>Procedimentos</strong>: Analisar os valores obtidos na medi&ccedil;&atilde;o e caso necess&aacute;rio sugerir melhorias para a m&eacute;trica</p>
</td>
</tr>
</tbody>
</table>

#### 2. 4. 2. Complexidade ciclomática

<table>
<tbody>
<tr>
<td>
<p><strong>Objetivo</strong><strong>da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Melhorar a manutenibilidade do c&oacute;digo</p>
</td>
</tr>
<tr>
<td>
<p><strong>F&oacute;rmula</strong></p>
</td>
</tr>
<tr>
<td>
<p><strong>Escala da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Escala Absoluta</p>
</td>
</tr>
<tr>
<td>
<p><strong>Coleta</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Anna Thais</p>
<p><strong>Periodicidade ou Evento</strong>:</p>
<p><strong>Procedimentos</strong>:</p>
</td>
</tr>
<tr>
<td>
<p><strong>An&aacute;lise</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Anna Thais</p>
<p><strong>Procedimentos</strong>: Analisar os valores obtidos na medi&ccedil;&atilde;o e caso necess&aacute;rio sugerir melhorias para a m&eacute;trica</p>
</td>
</tr>
</tbody>
</table>

#### 2. 4. 3. Complexidade de Halstead

<table>
<tbody>
<tr>
<td>
<p><strong>Objetivo</strong><strong>da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Melhorar a manutenibilidade do c&oacute;digo</p>
</td>
</tr>
<tr>
<td>
<p><strong>F&oacute;rmula</strong></p>
</td>
</tr>
<tr>
<td>
<p><strong>Escala da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Escala Racional</p>
</td>
</tr>
<tr>
<td>
<p><strong>Coleta</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Josu&eacute; Nascimento</p>
<p><strong>Periodicidade ou Evento</strong>: semanalmente</p>
<p><strong>Procedimentos</strong>:</p>
</td>
</tr>
<tr>
<td>
<p><strong>An&aacute;lise</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Josu&eacute; Nascimento</p>
<p><strong>Procedimentos</strong>: Analisar os valores obtidos na medi&ccedil;&atilde;o e caso necess&aacute;rio sugerir melhorias para a m&eacute;trica</p>
</td>
</tr>
</tbody>
</table>

#### 2. 4. 4. CLOC (Commented Lines Of Code)

<table>
<tbody>
<tr>
<td>
<p><strong> Objetivo</strong><strong>da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Melhorar a documenta&ccedil;&atilde;o do c&oacute;digo</p>
</td>
</tr>
<tr>
<td>
<p><strong>F&oacute;rmula</strong></p>
</td>
</tr>
<tr>
<td>
<p><strong>Escala da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Escala Absoluta</p>
</td>
</tr>
<tr>
<td>
<p><strong>Coleta</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Hugo Neves</p>
<p><strong>Periodicidade ou Evento</strong>: a cada 7 dias</p>
<p><strong>Procedimentos</strong>:</p>
</td>
</tr>
<tr>
<td>
<p><strong>An&aacute;lise</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Hugo Neves</p>
<br />
<p><strong>Procedimentos</strong>: : Analisar os valores obtidos na medi&ccedil;&atilde;o e caso necess&aacute;rio sugerir melhorias para a m&eacute;trica</p>
</td>
</tr>
</tbody>
</table>

#### 2. 4. 5. Índice de manutenibilidade

<table>
<tbody>
<tr>
<td>
<p><strong>Objetivo</strong><strong>da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Melhorar a manutenibilidade do c&oacute;digo</p>
</td>
</tr>
<tr>
<td>
<p><strong>F&oacute;rmula</strong></p>
</td>
<td>
<p>171 - 5.2 * ln(Complexidade de Halstead) - 0.23 * (Complexidade Ciclom&aacute;tica) - 16.2 * ln(LOC)</p>
</td>
</tr>
<tr>
<td>
<p><strong>Escala da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Escala Racional</p>
</td>
</tr>
<tr>
<td>
<p><strong>Coleta</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Igor Gabriel</p>
<p><strong>Periodicidade ou Evento</strong>: semanalmente</p>
<p><strong>Procedimentos</strong>:</p>
</td>
</tr>
<tr>
<td>
<p><strong>An&aacute;lise</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Igor Gabriel</p>
<p><strong>Procedimentos</strong>: Analisar os valores obtidos na medi&ccedil;&atilde;o e caso necess&aacute;rio sugerir melhorias para a m&eacute;trica</p>
</td>
</tr>
</tbody>
</table>

#### 2. 4. 6. Densidade de Comentário

<table>
<tbody>
<tr>
<td>
<p><strong>Objetivo</strong><strong>da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Melhorar a documenta&ccedil;&atilde;o do c&oacute;digo</p>
</td>
</tr>
<tr>
<td>
<p><strong>F&oacute;rmula</strong></p>
</td>
<td>
<p>CLOC/LOC</p>
</td>
</tr>
<tr>
<td>
<p><strong>Escala da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Escala Racional</p>
</td>
</tr>
<tr>
<td>
<p><strong>Coleta</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Josu&eacute; Nascimento</p>
<p><strong>Periodicidade ou Evento</strong>: semanalmente</p>
<p><strong>Procedimentos</strong>:</p>
</td>
</tr>
<tr>
<td>
<p><strong>An&aacute;lise</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Josu&eacute; Nascimento</p>
<p><strong>Procedimentos</strong>: Analisar os valores obtidos na medi&ccedil;&atilde;o e caso necess&aacute;rio sugerir melhorias para a m&eacute;trica</p>
</td>
</tr>
</tbody>
</table>

#### 2. 4. 7. Nível de conhecimento

<table>
<tbody>
<tr>
<td>
<p><strong>Objetivo</strong><strong>da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Verificar a produtividade individual</p>
</td>
</tr>
<tr>
<td>
<p><strong>F&oacute;rmula</strong></p>
</td>
<td>
<p>A medi&ccedil;&atilde;o ser&aacute; realizada atrav&eacute;s do quadro de conhecimento.Atrav&eacute;s de representa&ccedil;&otilde;es simb&oacute;licas que descrevem desde o Alto at&eacute; Baixo n&iacute;vel de conhecimento.</p>
</td>
</tr>
<tr>
<td>
<p><strong>Escala da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Escala Racional</p>
</td>
</tr>
<tr>
<td>
<p><strong>Coleta</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel: </strong>Roger Lenke</p>
<p><strong>Periodicidade ou Evento</strong>: semanalmente</p>
<p><strong>Procedimentos</strong>:</p>
</td>
</tr>
<tr>
<td>
<p><strong>An&aacute;lise</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel: </strong>Roger Lenke</p>
<p><strong>Procedimentos</strong>: Analisar os valores obtidos na medi&ccedil;&atilde;o e caso necess&aacute;rio sugerir melhorias para a m&eacute;trica</p>
<br /><br /></td>
</tr>
</tbody>
</table>

#### 2. 4. 8. Número de commits

<table>
<tbody>
<tr>
<td>
<p><strong>Objetivo</strong><strong>da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Verificar a produtividade individual</p>
</td>
</tr>
<tr>
<td>
<p><strong>F&oacute;rmula</strong></p>
</td>
<td>
<p>A medi&ccedil;&atilde;o ser&aacute; realizada por Sprint, atrav&eacute;s do n&uacute;mero de commits de cada contribuidor, fornecido pelo GitHub.</p>
</td>
</tr>
<tr>
<td>
<p><strong>Escala da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Escala Absoluta</p>
</td>
</tr>
<tr>
<td>
<p><strong>Coleta</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Allan Jefrey</p>
<p><strong>Periodicidade ou Evento</strong>: semanalmente</p>
<p><strong>Procedimentos</strong>:</p>
</td>
</tr>
<tr>
<td>
<p><strong>An&aacute;lise</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Allan Jefrey</p>
<p><strong>Procedimentos</strong>: Analisar os valores obtidos na medi&ccedil;&atilde;o e caso necess&aacute;rio sugerir melhorias para a m&eacute;trica</p>
<br /><br /></td>
</tr>
</tbody>
</table>
<p><br /><br /></p>

#### 2. 4. 9. Variabilidade de pontos de história

<table>
<tbody>
<tr>
<td>
<p><strong>Objetivo</strong><strong>da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Verificar a precis&atilde;o de estimativas da equipe</p>
</td>
</tr>
<tr>
<td>
<p><strong>F&oacute;rmula</strong></p>
</td>
<td>
<p>A medi&ccedil;&atilde;o ser&aacute; realizada atrav&eacute;s da ferramenta ZenHub utilizada no reposit&oacute;rio.</p>
</td>
</tr>
<tr>
<td>
<p><strong>Escala da Medi&ccedil;&atilde;o</strong></p>
</td>
<td>
<p>Escala Absoluta</p>
</td>
</tr>
<tr>
<td>
<p><strong>Coleta</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel</strong>: Hugo Neves</p>
<p><strong>Periodicidade ou Evento</strong>: semanalmente</p>
<p><strong>Procedimentos</strong>:</p>
</td>
</tr>
<tr>
<td>
<p><strong>An&aacute;lise</strong></p>
</td>
<td>
<p><strong>Respons&aacute;vel: </strong>Hugo Neves</p>
<p><strong>Procedimentos</strong>: Analisar os valores obtidos na medi&ccedil;&atilde;o e caso necess&aacute;rio sugerir melhorias para a m&eacute;trica</p>
</td>
</tr>
</tbody>
</table>



###  2. 5. **Indicadores**

<table>
<tbody>
<tr>
<td>
<p>INDICADOR</p>
</td>
<td>
<p>Complexidade Ciclom&aacute;tica</p>
</td>
</tr>
<tr>
<td>
<p>RESPONS&Aacute;VEL PELA COLETA</p>
</td>
<td>
<p>Anna Thais</p>
</td>
</tr>
<tr>
<td>
<p>OBJETIVO</p>
</td>
<td>
<p>Obter valores para a complexidade de McCabe com o intuito de acompanhar a manutenibilidade do c&oacute;digo</p>
</td>
</tr>
<tr>
<td>
<p>DEFINI&Ccedil;&Atilde;O</p>
</td>
</tr>
<tr>
<td>
<p>F&Oacute;RMULA</p>
</td>
</tr>
<tr>
<td>
<p>AN&Aacute;LISE</p>
</td>
<td>
<p><strong>Bom: </strong>Abaixo de 20</p>
<p><strong>Medidas:</strong> Manter as pr&aacute;ticas de desenvolvimento a fim de evitar que a complexidade dos m&eacute;todos cres&ccedil;a</p>
<br />
<p><strong>Ruim: </strong>Maior ou igual a 20</p>
<p><strong>Medidas: </strong>Direcionar aten&ccedil;&atilde;o da equipe para a complexidade do c&oacute;digo e criar pend&ecirc;ncias e tarefas de refatora&ccedil;&atilde;o.</p>
</td>
</tr>
<tr>
<td>
<p>FREQU&Ecirc;NCIA</p>
</td>
<td>
<p>Semanalmente</p>
</td>
</tr>
<tr>
<td>
<p>ORIGEM</p>
</td>
<td>
<p>Repositorio Github</p>
</td>
</tr>
</tbody>
</table>

| INDICADOR | Loc por metodo |
| --- | --- |
| RESPONSÁVEL PELA COLETA | Allan Jefrey |
| OBJETIVO | Verificar a quantidade de linhas por método a fim de evitar Alta coesão de código |
| DEFINIÇÃO |   |
| FÓRMULA |   |
| ANÁLISE |   |
| FREQUÊNCIA | Semanal |
| ORIGEM | Repositorio Github |

| INDICADOR | Complexidade de Halstead |
| --- | --- |
| RESPONSÁVEL PELA COLETA | Josué Nascimento |
| OBJETIVO | Calcular a complexidade de Halstead afim de melhorar a manutenibilidade do código com |
| DEFINIÇÃO |   |
| FÓRMULA |   |
| ANÁLISE |   |
| FREQUÊNCIA | Semanal |
| ORIGEM | Repositorio Github |

| INDICADOR | CLOC |
| --- | --- |
| RESPONSÁVEL PELA COLETA | Hugo Neves |
| OBJETIVO | Calcular o CLOC afim de manter o codigo com boa documentação |
| DEFINIÇÃO |   |
| FÓRMULA |   |
| ANÁLISE |   |
| FREQUÊNCIA | Semanal |
| ORIGEM | Repositorio Github |

| INDICADOR | Indice de manutenibilidade |
| --- | --- |
| RESPONSÁVEL PELA COLETA | Igor Gabriel |
| OBJETIVO | Calcular Indice de manutenibilidade do codigo |
| DEFINIÇÃO |   |
| FÓRMULA |   |
| ANÁLISE |   |
| FREQUÊNCIA | Semanal |
| ORIGEM | Repositorio Github |

| INDICADOR | Densidade de Comentario |
| --- | --- |
| RESPONSÁVEL PELA COLETA | Josué Nascimento |
| OBJETIVO | Coletar a quantidade de comentários presentes no código do projeto |
| DEFINIÇÃO |   |
| FÓRMULA |   |
| ANÁLISE |   |
| FREQUÊNCIA | Semanal |
| ORIGEM | Repositorio Github |

| INDICADOR | Nível de conhecimento |
| --- | --- |
| RESPONSÁVEL PELA COLETA | Roger Lenke |
| OBJETIVO | Medir a o nível de conhecimento da equipe |
| DEFINIÇÃO |   |
| FÓRMULA |   |
| ANÁLISE |   |
| FREQUÊNCIA | Semanal |
| ORIGEM | Quadro de conhecimento da equipe |

| INDICADOR | Numero de commits |
| --- | --- |
| RESPONSÁVEL PELA COLETA | Allan Jefrey |
| OBJETIVO | Medir a proatividade da equipe de desenvolvimento |
| DEFINIÇÃO |   |
| FÓRMULA |   |
| ANÁLISE |   |
| FREQUÊNCIA | Semanal |
| ORIGEM | Repositorio Github |

| INDICADOR | Variabilidade de pontos por historia |
| --- | --- |
| RESPONSÁVEL PELA COLETA | Hugo Neves |
| OBJETIVO |   |
| DEFINIÇÃO |   |
| FÓRMULA |   |
| ANÁLISE |   |
| FREQUÊNCIA | Semanal |
| ORIGEM | Zenhub do repositorio |
