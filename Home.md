Welcome to the Analisa-SuSy wiki!

See: [Documents](https://drive.google.com/drive/folders/0B0GCXlrkAQIYTmt5WE14OVRmSEU)

***

Learn more about [How It Works](https://github.com/jnortiz/Analisa-SuSy/wiki) and [How To Use](https://github.com/jnortiz/Analisa-SuSy/wiki).

# Suporte a Métricas
<table>
	<thead>
		<tr>
			<th>Métrica</th>
			<th>Status</th>
                        <th>Descrição</th>
		</tr>
	</thead>
	<tbody>
		<tr>
			<td>COMF</td>
			<td>Implementado - COMMENT_HIS_COMF</td>
                        <td> Densidade do comentário. Razão de comentários para "declarações" </td>
		</tr>
		<tr>
			<td>CAMINHO</td>
			<td>Implementado - FUNC_PATHS</td>
                        <td> Número de caminhos de execução não cíclicos na função </td>
		</tr>
<tr>
			<td>VAMOS PARA</td>
			<td>Implementado - KW_GOTO_CNTeRAW_KW_GOTO_CNT</td>
                        <td>Número de declarações GOTO</td>
		</tr>
<tr>
			<td>V (G)</td>
			<td>Implementado - MCCABEeRAW_MCCABE</td>
                        <td>Complexidade ciclomática</td>
		</tr>
<tr>
			<td>CHAMADA</td>
			<td>Implementado - HIS_CALLING</td>
                        <td>Número de funções diferentes que chamam esta função. Observe que as funções chamadas via ponteiro de função não são contadas.</td>
		</tr>
<tr>
			<td>CHAMADAS</td>
			<td>Implementado - OP_FN_CALL_UNIQUE_CNT</td>
                        <td>Número de funções diferentes chamadas. Observe que as funções chamadas via ponteiro de função não são contadas</td>
		</tr>
<tr>
			<td>PARAM</td>
			<td>Implementado - STMT_HIS_PARAM</td>
                        <td>Número de parâmetros da função. Observe que apenas uma variante desta métrica existe, pois os parâmetros ocultos nas macros ainda são parâmetros.</td>
		</tr>
<tr>
			<td>STMT</td>
			<td>Implementado - STMT_CNTeRAW_STMT_CNT</td>
                        <td>Número de instruções por função.</td>
		</tr>
<tr>
			<td>NÍVEL</td>
			<td>Implementado - FUNC_NESTING</td>
                        <td>Número de instruções por função.</td>
		</tr>
<tr>
			<td>NÍVEL</td>
			<td>Implementado - FUNC_NESTING</td>
                        <td>Profundidade de aninhamento dentro de uma função. Observe que HIS diz que isso é definido como "Níveis máximos de aninhamento dentro de uma função + 1", no entanto, o intervalo permitido é 0-4, o que não parece consistente. FUNC_DEPTHNesta implementação é zero para uma função vazia</td>
		</tr>
<tr>
			<td>RETORNA</td>
			<td>Implementado - RETURN_POINT_CNT</td>
                        <td>Número de pontos de retorno em uma função. Observe que apenas uma variante desta métrica existe, pois os pontos de retorno escondidos nas macros ainda são pontos de retorno. Observe a Edição 54 com relação a essa métrica.</td>
		</tr>
<tr>
			<td>S</td>
			<td>Não planejado</td>
                        <td></td>
		</tr>
<tr>
			<td>VOCF</td>
			<td>Implementado - HIS_VOCF</td>
                        <td>Indicador de escopo da linguagem</td>
		</tr>
<tr>
			<td>NOMV</td>
			<td>Não planejado</td>
                        <td></td>
		</tr>
<tr>
			<td>NOMVPR</td>
			<td>Não planejado</td>
                        <td></td>
		</tr>
<tr>
			<td>Ap_cg_cycle</td>
			<td>Não planejado</td>
                        <td></td>
		</tr>
	</tbody>
</table>