O serviço de planos é um conjunto de webservices que disponibiliza operação de venda recorrente através de cartão de crédito, boleto e wallet, com base em políticas de cobrança pré-definidas, como frequência da cobrança, valor, forma de pagamento, período de carência e tolerância em caso de atraso.

Um plano define como assinaturas serão vendidas, renovadas e faturadas. Por exemplo, uma academia pode possuir um "Plano mensal" que é renovado automaticamente todo mês, ou um "Plano bimestral", renovado automaticamente a cada dois meses.

Na criação de planos é possível informar a frequência (frequency) de cobrança do plano, podendo ser diário, mensal, semanal ou anual, bem como o intervalo (interval) de cobrança com base na frequência definida, ou seja, caso a frequência seja mensal e o intervalo dois (02) a cobrança será feita a cada dois meses.

Planos são gerenciados por marketplace, sendo possível criar múltiplos planos com diferentes políticas de cobrança, cada qual com seu valor em centavos, formas de pagamentos permitidas, período de carência para primeira cobrança e prazo de tolerância em caso de atraso no pagamento.

## O objeto plano
<table>
	<tbody>
		<tr>
			<td>frequency</td>
			<td>(string), (Obrigatório) - Frequencia de cobrança (Diário = dialy, Mensal = monthly, Semanal = weekly, Anual = annually).</td>
		</tr>
		<tr>
			<td>interval</td>
			<td>(integer), (Obrigatório) - intervalo entre frequencia de cobrança.</td>
		</tr>
		<tr>
			<td>amount</td>
			<td>(integer), (Obrigatório) - Valor do plano (Ex: R$ 10,00 = 10 ou R$ 10,50 = 10.50).</td>
		</tr>
		<tr>
			<td>description</td>
			<td>(string), (Obrigatório) - Descrição do plano.</td>
		</tr>
		<tr>
			<td>name</td>
			<td>(string), (Obrigatório) - Nome do plano.</td>
		</tr>
		<tr>
			<td>grace_period</td>
			<td>(integer) - perído (dias) de carência para a primeira cobrança do plano.</td>
		</tr>
		<tr>
			<td>tolerance_period</td>
			<td>(integer) - perído de tolerancia caso haja falha de pagamento.</td>
		</tr>
		<tr>
			<td>duration</td>
			<td>(integer) - tempo de duração do plano em relação à frequencia escolhida.</td>
		</tr>
	</tbody>
</table>

## Criar plano
Cria um objeto plano.
```
Curl --request POST\
--header "Content-Type: application/json" \
--Authorization Bearer SEU TOKEN \
--url api/v1/plans \

--data'{
	"frequency":"monthly",
	"amount":"10",
	"description": "DESCRIÇÃO DO PLANO",
	"name": "NOME DO PLANO",
	"interval": "1",
	"grace_period" : "0",
	"tolerance_period":"0",
	"duration":"0",
	"currency":"BRL"
}'
```
## Alterar plano
Altera um objeto plano
```
Curl --request PUT\
--header "Content-Type: application/json" \
--Authorization Bearer SEU TOKEN \
--url api/v1/plans \
--data'--data'{
	"frequency":"monthly",
	"amount":"15",
	"description": "DESCRIÇÃO DO PLANO",
	"name": "NOME DO PLANO",
	"interval": "1",
	"grace_period" : "0",
	"tolerance_period":"0",
	"duration":"0",
	"currency":"BRL"
}'

```

## Buscar plano
Retorna um objeto plano.
```
Curl --request GET\
--header "Content-Type: application/json" \
--Authorization Bearer SEU TOKEN \
--url api/v1/plans/{plan_id} \
```
## Listar planos
Lista todos os planos cadastrado em sua conta.
```
Curl --request GET\
--header "Content-Type: application/json" \
--Authorization Bearer SEU TOKEN \
--url api/v1/plans/ \
```
## Remover plano
Remove um objeto plano
```
Curl --request DELETE\
--header "Content-Type: application/json" \
--Authorization Bearer SEU TOKEN \
--url api/v1/plans/{plan_id} \
```