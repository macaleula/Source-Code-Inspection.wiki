
<h1>1&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Engenharia de Requisitos</h1>
<p>&nbsp;</p>
<p>As esta&ccedil;&otilde;es de trem freq&uuml;entemente fornecem m&aacute;quinas de vender bilhetes que imprimem um bilhete quando um cliente insere a quantia correta para pagar a passagem. Caso o cliente insira uma quantia diferente, ele pode solicitar o troco. As m&aacute;quinas mant&ecirc;m uma soma total da quantidade de dinheiro que coletou durante toda sua opera&ccedil;&atilde;o.</p>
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
<p>6. O sistema volta a tela principal. Caso de Uso &eacute; encerrado.</p>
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

<img src="https://github.com/macaleula/Source-Code-Inspection/blob/master/tela%20principal.png" alt="tela principal">


<p>&nbsp;</p>
<p>&nbsp;</p>
<h1>2&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Projeto Orientado a Objetos</h1>
<p>&nbsp;</p>
<h2>2.1&nbsp;&nbsp;&nbsp; Diagrama de Classes Principal</h2>
<p>&nbsp;</p>
<p>&nbsp;</p>

<img src="https://github.com/macaleula/Source-Code-Inspection/blob/master/diagrama_classe.png" alt="diagrama_classes">

<p>&nbsp;</p>
<p>&nbsp;</p>
<h2>2.2&nbsp;&nbsp;&nbsp; Diagrama de Classes de intera&ccedil;&atilde;o</h2>

<img src="https://github.com/macaleula/Source-Code-Inspection/blob/master/diagrama_interacao.png" alt="diagrama_interacao">

<h2>2.3&nbsp;&nbsp;&nbsp; Diagrama de Seq&uuml;&ecirc;ncia &ndash; Inserir dinheiro</h2>
<p>&nbsp;</p>

<img src="https://github.com/macaleula/Source-Code-Inspection/blob/master/diagrama_sequencia_inserir_dinheiro.png" alt="diagrama_sequencia_inserir_dinheiro">

<p>&nbsp;</p>
<h2>2.4&nbsp;&nbsp;&nbsp; Diagrama de Seq&uuml;&ecirc;ncia &ndash; Solicitar bilhete</h2>
<p>&nbsp;</p>

<img src="https://github.com/macaleula/Source-Code-Inspection/blob/master/diagrama_sequencia_solicitar_bilhete.png" alt="diagrama_sequencia_solicitar_dinheiro">

<p>&nbsp;</p>
<h2>2.5&nbsp;&nbsp;&nbsp; Diagrama de Seq&uuml;&ecirc;ncia &ndash; Solicitar troco</h2>
<p>&nbsp;</p>

<img src="https://github.com/macaleula/Source-Code-Inspection/blob/master/diagrama_sequencia_solicitar_troco.png" alt="diagrama_sequencia_solicitar_troco">

<p>&nbsp;</p>
<p>&Eacute; importante salientar que estes diagramas representam apenas o fluxo principal dos casos de uso.</p>
<p>&nbsp;</p>
<p>&nbsp;</p>
