# LeitorReg-Vendas
Sistema em Excel para gerenciar entradas, cadastros e vendas,
funcionando tanto com leitor de código de barras quanto por digitação manual.

**Estoque e Cadastro**
Ao ler ou digitar um código existente, o sistema soma +1 no saldo
e registra a movimentação nas abas Estoque e Unitário.
Para códigos novos, abre um cadastro guiado em 5 etapas
(nome, categoria, fornecedor, custo e venda).
Conta também com opções para desfazer a última leitura
e excluir unidades específicas do estoque.

**Frente de Caixa (Vendas)**
Gera cupons numerados (ex: V-0001) com carrinho em tempo real,
agrupando itens repetidos e validando o saldo disponível.
Permite estornar itens antes do fechamento e, ao finalizar,
dá baixa automática no estoque e calcula o lucro na aba Vendas.

**Segurança**
Valida dígitos verificadores (EAN/UPC), bloqueia leituras duplicadas,
emite alertas sonoros e mantém as planilhas protegidas contra edição manual.
Não esqueça de desbloquear o arquivo para utilização de macros nas propriedades dele.
