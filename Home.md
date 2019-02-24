Ordem	Obrigatório	Campo	Descrição
0	*	version	Versão do token QRPague.
1	*	id	Número único (UUID) do token QRPague.
2		label	Descrição da transação.
3	*	valor	Valor da transação em formato (9999.99).
4	*	moeda	Moeda da transação (BRL)
5	*	emissor	CPF/CNPJ do emissor do token.
6	*	isbn	ISBN da instituição financeira emissora.
7	*	nome	Nome do emissor do token.
8	*	agencia	Número da agência do emissor.
9	*	conta	Número da conta do emissor.
10		destinatario	CPF/CNPJ do destinatário (quando um token só pode ser pago por um destinatário)
11		url_detalhe	URL de detalhamento da transação.
12		metadados	Qualquer metadados de livre escolha de cada instituição financeira.
13	*	created_at	Timestamp da data de criação do token QRPague.
14		valid_until	Timestamp da data de expiração do token. Quando não informado significa que o token não expira.
14	*	assinatura	Hash (ECDSA) da assinatura efetuada pela instituição financeira que gerou o token.

