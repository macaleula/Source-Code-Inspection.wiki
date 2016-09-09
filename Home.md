
<h1>1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Engenharia de Requisitos</h1>
<p>&nbsp;</p>
<p>As esta&ccedil;&otilde;es de trem freq&uuml;entemente fornecem m&aacute;quinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. As m&aacute;quinas mant&ecirc;m uma soma total da quantidade de dinheiro que coletou durante toda sua opera&ccedil;&atilde;o.</p>
<p>&nbsp;</p>
<h2>1.1&nbsp;&nbsp;&nbsp; Cat&aacute;logo dos Atores</h2>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td width="159">
<p><strong>Ator</strong></p>
</td>
<td width="417">
<p><strong>Descri&ccedil;&atilde;o</strong></p>
</td>
</tr>
<tr>
<td width="159">
<p>Cliente</p>
</td>
<td width="417">
<p>Usu&aacute;rio da m&aacute;quina de vender bilhetes.</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h2>1.2&nbsp;&nbsp;&nbsp; Diagrama dos Casos de Uso</h2>
<p>&nbsp;</p>

<img src="https://raw.githubusercontent.com/macaleula/Source-Code-Inspection/master/caso%20uso.jpg" alt="caso de uso">

<p>&nbsp;</p>
<p>&nbsp;</p>
<h2>1.3&nbsp;&nbsp;&nbsp; Especifica&ccedil;&atilde;o dos Casos de Uso</h2>
<p>&nbsp;</p>
<h3>1.3.1&nbsp; CSU01 &ndash; Inserir dinheiro</h3>
<p>&nbsp;</p>
<table width="576">
<tbody>
<tr>
<td width="148">
<p><strong>Identificador</strong></p>
</td>
<td width="429">
<p>CSU01</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Nome</strong></p>
</td>
<td width="429">
<p>Inserir dinheiro</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Atores</strong></p>
</td>
<td width="429">
<p>Cliente</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Sum&aacute;rio</strong></p>
</td>
<td width="429">
<p>Uma quantia de dinheiro &eacute; inserida na m&aacute;quina. &Eacute; importante ressaltar que essa quantia sempre &eacute; representada por uma &uacute;nica nota de papel-moeda.</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Complexidade</strong></p>
</td>
<td width="429">
<p>M&eacute;dio</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Regras de Neg&oacute;cio</strong></p>
</td>
<td width="429">
<p>N/D</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Pr&eacute;-condi&ccedil;&otilde;es</strong></p>
</td>
<td width="429">
<p>N/D</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>P&oacute;s-condi&ccedil;&atilde;o</strong></p>
</td>
<td width="429">
<p>O valor inserido &eacute; adicionado ao saldo total dispon&iacute;vel.</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Pontos de Inclus&atilde;o</strong></p>
</td>
<td width="429">
<p>N/D</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Pontos de Extens&atilde;o</strong></p>
</td>
<td width="429">
<p>N/D</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td colspan="2" width="576">
<p><strong>Fluxo Principal</strong></p>
</td>
</tr>
<tr>
<td width="288">
<p><strong>A&ccedil;&otilde;es do Ator</strong></p>
</td>
<td width="288">
<p><strong>A&ccedil;&otilde;es do Sistema</strong></p>
</td>
</tr>
<tr>
<td width="288">
<p>1. O Cliente insere uma nota de papel-moeda.</p>
</td>
<td width="288">
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>2. O Sistema mostra uma mensagem informando para o Cliente aguardar alguns instantes.</p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>3. O Sistema valida a nota de papel-moeda inserida.</p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>4. O Sistema adiciona o valor ao saldo dispon&iacute;vel.</p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>5. O Sistema informa que a nota de papel-moeda foi aceita.</p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>6. O sistema informa o saldo atual. Caso de Uso &eacute; encerrado.</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td colspan="2" width="576">
<p><strong>Fluxo de Exce&ccedil;&atilde;o 1: 3a. O Sistema n&atilde;o valida a nota de papel-moeda.</strong></p>
</td>
</tr>
<tr>
<td width="288">
<p><strong>A&ccedil;&otilde;es do Ator</strong></p>
</td>
<td width="288">
<p><strong>A&ccedil;&otilde;es do Sistema</strong></p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>1. O Sistema devolve a nota de papel-moeda.</p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>2. Enquanto o Cliente n&atilde;o retirar a nota de papel-moeda, o Sistema informa que a nota de papel-moeda &eacute; inv&aacute;lida.</p>
</td>
</tr>
<tr>
<td width="288">
<p>3. O Cliente retira a nota de papel-moeda.</p>
</td>
<td width="288">
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>4. Volta ao passo 6 do Fluxo Principal.</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h3>1.3.2&nbsp; CSU02 &ndash; Solicitar bilhete</h3>
<p>&nbsp;</p>
<table width="576">
<tbody>
<tr>
<td width="148">
<p><strong>Identificador</strong></p>
</td>
<td width="429">
<p>CSU02</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Nome</strong></p>
</td>
<td width="429">
<p>Solicitar bilhete</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Atores</strong></p>
</td>
<td width="429">
<p>Cliente</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Sum&aacute;rio</strong></p>
</td>
<td width="429">
<p>Um &uacute;nico bilhete de transporte &eacute; impresso.</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Complexidade</strong></p>
</td>
<td width="429">
<p>F&aacute;cil</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Regras de Neg&oacute;cio</strong></p>
</td>
<td width="429">
<p>N/D</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Pr&eacute;-condi&ccedil;&otilde;es</strong></p>
</td>
<td width="429">
<p>N/D</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>P&oacute;s-condi&ccedil;&atilde;o</strong></p>
</td>
<td width="429">
<p>Um bilhete &eacute; impresso e seu valor &eacute; debitado do saldo dispon&iacute;vel.</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Pontos de Inclus&atilde;o</strong></p>
</td>
<td width="429">
<p>N/D</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Pontos de Extens&atilde;o</strong></p>
</td>
<td width="429">
<p>N/D</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td colspan="2" width="576">
<p><strong>Fluxo Principal</strong></p>
</td>
</tr>
<tr>
<td width="288">
<p><strong>A&ccedil;&otilde;es do Ator</strong></p>
</td>
<td width="288">
<p><strong>A&ccedil;&otilde;es do Sistema</strong></p>
</td>
</tr>
<tr>
<td width="288">
<p>1. O Cliente solicita impress&atilde;o do bilhete de transporte.</p>
</td>
<td width="288">
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>2. O Sistema verifica o saldo e emite o bilhete.</p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>3. O sistema informa o saldo atual. Caso de Uso &eacute; encerrado.</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td colspan="2" width="576">
<p><strong>Fluxo de Exce&ccedil;&atilde;o 1: 2a. O saldo &eacute; insuficiente para emiss&atilde;o do bilhete.</strong></p>
</td>
</tr>
<tr>
<td width="288">
<p><strong>A&ccedil;&otilde;es do Ator</strong></p>
</td>
<td width="288">
<p><strong>A&ccedil;&otilde;es do Sistema</strong></p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>1. O Sistema informa que o saldo &eacute; insuficiente.</p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>2. Volta ao passo 3 do Fluxo Principal.</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h3>1.3.2&nbsp; CSU03 &ndash; Solicitar troco</h3>
<p>&nbsp;</p>
<table width="576">
<tbody>
<tr>
<td width="148">
<p><strong>Identificador</strong></p>
</td>
<td width="429">
<p>CSU03</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Nome</strong></p>
</td>
<td width="429">
<p>Solicitar troco</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Atores</strong></p>
</td>
<td width="429">
<p>Cliente</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Sum&aacute;rio</strong></p>
</td>
<td width="429">
<p>O troco &eacute; devolvido. Vale ressaltar que o troco tamb&eacute;m &eacute; em nota de papel-moeda.</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Complexidade</strong></p>
</td>
<td width="429">
<p>F&aacute;cil</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Regras de Neg&oacute;cio</strong></p>
</td>
<td width="429">
<p>N/D</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Pr&eacute;-condi&ccedil;&otilde;es</strong></p>
</td>
<td width="429">
<p>N/D</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>P&oacute;s-condi&ccedil;&atilde;o</strong></p>
</td>
<td width="429">
<p>O valor em nota de papel-moeda &eacute; devolvido e o saldo dispon&iacute;vel &eacute; zerado.</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Pontos de Inclus&atilde;o</strong></p>
</td>
<td width="429">
<p>N/D</p>
</td>
</tr>
<tr>
<td width="148">
<p><strong>Pontos de Extens&atilde;o</strong></p>
</td>
<td width="429">
<p>N/D</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<table>
<tbody>
<tr>
<td colspan="2" width="576">
<p><strong>Fluxo Principal</strong></p>
</td>
</tr>
<tr>
<td width="288">
<p><strong>A&ccedil;&otilde;es do Ator</strong></p>
</td>
<td width="288">
<p><strong>A&ccedil;&otilde;es do Sistema</strong></p>
</td>
</tr>
<tr>
<td width="288">
<p>1. O Cliente solicita devolu&ccedil;&atilde;o do saldo restante como troco.</p>
</td>
<td width="288">
<p>&nbsp;</p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>2. O Sistema verifica o saldo e devolve a quantidade do saldo em notas de papel-moeda.</p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>3. O Sistema zera o valor do saldo.</p>
</td>
</tr>
<tr>
<td width="288">
<p>&nbsp;</p>
</td>
<td width="288">
<p>3. O sistema informa o saldo atual. Caso de Uso &eacute; encerrado.</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<h2>1.4&nbsp;&nbsp;&nbsp; Prot&oacute;tipos</h2>
<p>&nbsp;</p>
<h3>1.4.1&nbsp; Tela principal</h3>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h1>2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Projeto Orientado a Objetos</h1>
<p>&nbsp;</p>
<h2>2.1&nbsp;&nbsp;&nbsp; Diagrama de Classes Principal</h2>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h2>2.2&nbsp;&nbsp;&nbsp; Diagrama de Classes de intera&ccedil;&atilde;o</h2>
<p>&nbsp;</p>
<h2>2.3&nbsp;&nbsp;&nbsp; Diagrama de Seq&uuml;&ecirc;ncia &ndash; Inserir dinheiro</h2>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h2>2.4&nbsp;&nbsp;&nbsp; Diagrama de Seq&uuml;&ecirc;ncia &ndash; Solicitar bilhete</h2>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h2>2.5&nbsp;&nbsp;&nbsp; Diagrama de Seq&uuml;&ecirc;ncia &ndash; Solicitar troco</h2>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&Eacute; importante salientar que estes diagramas representam apenas o fluxo principal dos casos de uso.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h1>3&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Inspe&ccedil;&atilde;o</h1>
<p>&nbsp;</p>
<p>Crie um relat&oacute;rio com o resultado da inspe&ccedil;&atilde;o deste documento. Liste os defeitos e <sub>+</sub>apresente onde foram encontrados. Classifique os defeitos por categoria (veja tabela abaixo) e quanto &agrave; severidade (baixa/m&eacute;dia/alta).</p>
<p>&nbsp;</p>
<p>Tabela 1. Defeitos de requisitos [Shull 1998].</p>
<table>
<tbody>
<tr>
<td width="147">
<p><strong>Tipos de Defeito </strong></p>
</td>
<td width="411">
<p><strong>Descri&ccedil;&atilde;o </strong></p>
</td>
</tr>
<tr>
<td width="147">
<p>Omiss&atilde;o</p>
</td>
<td width="411">
<p>Deve-se &agrave; omiss&atilde;o ou neglig&ecirc;ncia de alguma informa&ccedil;&atilde;o necess&aacute;ria ao desenvolvimento do software.</p>
</td>
</tr>
<tr>
<td width="147">
<p>Ambiguidade</p>
</td>
<td width="411">
<p>Ocorre quando uma determinada informa&ccedil;&atilde;o n&atilde;o &eacute; bem definida, permitindo assim uma interpreta&ccedil;&atilde;o subjetiva, que pode levar a m&uacute;ltiplas interpreta&ccedil;&otilde;es.</p>
</td>
</tr>
<tr>
<td width="147">
<p>Fato incorreto</p>
</td>
<td width="411">
<p>Informa&ccedil;&otilde;es dos artefatos do sistema que s&atilde;o contradit&oacute;rias com o conhecimento que se tem do dom&iacute;nio da aplica&ccedil;&atilde;o.</p>
</td>
</tr>
<tr>
<td width="147">
<p>Inconsist&ecirc;ncia</p>
</td>
<td width="411">
<p>Ocorre quando duas ou mais informa&ccedil;&otilde;es s&atilde;o contradit&oacute;rias entre si.</p>
</td>
</tr>
<tr>
<td width="147">
<p>Informa&ccedil;&atilde;o estranha</p>
</td>
<td width="411">
<p>Informa&ccedil;&atilde;o desnecess&aacute;ria inclu&iacute;da nos requisitos do software que esta sendo desenvolvido</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p>Tabela 2. Defeitos de c&oacute;digo [Jones 2009].</p>
<table>
<tbody>
<tr>
<td width="143">
<p><strong>Tipos de Defeito </strong></p>
</td>
<td width="408">
<p><strong>Descri&ccedil;&atilde;o </strong></p>
</td>
</tr>
<tr>
<td width="143">
<p>Comiss&atilde;o</p>
</td>
<td width="408">
<p>Ocorre quando existe algum segmento de c&oacute;digo que foi implementado incorretamente, i.e., cuja implementa&ccedil;&atilde;o &eacute; diferente do que foi especificado.</p>
</td>
</tr>
<tr>
<td width="143">
<p>Inicializa&ccedil;&atilde;o</p>
</td>
<td width="408">
<p>Ocorre quando se tenta acessar uma vari&aacute;vel que n&atilde;o foi inicializada.</p>
</td>
</tr>
<tr>
<td width="143">
<p>Computa&ccedil;&atilde;o</p>
</td>
<td width="408">
<p>Similar ao defeito de comiss&atilde;o; ocorre quando um valor &eacute; definido erroneamente para uma vari&aacute;vel.</p>
</td>
</tr>
<tr>
<td width="143">
<p>Desempenho</p>
</td>
<td width="408">
<p>Algumas rotinas executam comandos ou la&ccedil;os (<em>loops</em>) desnecess&aacute;rios.</p>
</td>
</tr>
<tr>
<td width="143">
<p>Controle</p>
</td>
<td width="408">
<p>Ocorre quando um comando de desvio condicional &eacute; usado de forma incorreta.</p>
</td>
</tr>
<tr>
<td width="143">
<p>Excesso</p>
</td>
<td width="408">
<p>Existem trechos de c&oacute;digo irrelevantes e desnecess&aacute;rios.</p>
</td>
</tr>
<tr>
<td width="143">
<p>Dados</p>
</td>
<td width="408">
<p>Ocorre quando uma estrutura de dados &eacute; manipulada de forma incorreta (por exemplo, quando se tenta acessar um &iacute;ndice inexistente de um vetor/matriz).</p>
</td>
</tr>
</tbody>
</table>
<p>&nbsp;</p>
<p>&nbsp;</p>
<h1>4&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Refer&ecirc;ncias</h1>
<p>&nbsp;</p>
<p>P&ouml;tter, H.; Schots, M. , 2011. InspectorX: <em>Um Jogo para o Aprendizado em Inspe&ccedil;&atilde;o de Software</em>. Anais do FEES11 - F&oacute;rum de Educa&ccedil;&atilde;o em Engenharia de Software, S&atilde;o Paulo-SP, Brasil.</p>
<p>Jones, C., 2009. <em>Software Engineering Best Practices</em>, McGraw-Hill Inc., New York, USA.</p>
<p>Shull, F., 1998. <em>Developing Techniques for Using Software Documents: A Series of Empirical Studies</em>, Ph.D. Thesis, University of Maryland, College Park.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
<p>&nbsp;</p>