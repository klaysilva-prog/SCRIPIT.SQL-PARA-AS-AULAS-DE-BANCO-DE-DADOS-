

-- Selecionar as casas com números 
-- iguais ou maiores que 150;
SELECT * FROM enderecos
WHERE bairro = "Sao Jose" AND estado = "PE"
;

SELECT * FROM enderecos
WHERE bairro = "Sao Jose" AND estado = "PE";

-- OR, AND BETWEEN

#ATIVIDADE
/*
Escolha uma tabela e baseando-se em suas colunas
e dados, pense em algum problema/pergunta
que poderia ser respondida com os dados da tabela
a partir de uma consulta SQL.*/

/*Todos os endereços da região sudeste*/
SELECT * FROM enderecos
WHERE estado = "SP" OR 
estado = "RJ" OR 
estado = "MG" OR 
estado = "ES"
ORDER BY estado;

/*Buscar nome específico na tabela cliente*/
SELECT nome FROM clientes
WHERE nome ="maria";

/*Quais clientes estão pagando mais de
R$500.00 em ordem crescente e o id*/
SELECT preco_total, hospedagem_id
FROM alugueis
WHERE preco_total >= 500
ORDER BY preco_total ASC;

/*Qual o ticket médio das pessoas na
plataforma*/
SELECT * FROM alugueis;
-- AVG( ): média 
SELECT cliente_id, AVG(preco_total) 
AS ticket_medio
FROM alugueis 
GROUP BY cliente_id;

/*Quais dias tem maiores quantidades reservas*/
SELECT cliente_id, AVG(datediff(data_fim,data_inicio)) 
AS media_dias_estadias 
FROM alugueis
GROUP BY cliente_id
ORDER BY media_dias_estadias DESC;


/*Exibir os 10 proprietários com muitas 
propriedades ativas*/
SELECT * FROM proprietarios;
SELECT * FROM hospedagens
WHERE ativo = 1; 
/**/
#
-- Selecionar os nomes dos proprietários
SELECT p.nome AS nome_proprietario
FROM proprietarios p;

-- Contar quantas hospedagens cada proprietário tem
SELECT COUNT(h.hospedagem_id) AS total_hosp_atv
FROM hospedagens h;

-- Juntando as duas consultas
SELECT p.nome AS nome_proprietario,
COUNT(h.hospedagem_id) AS total_hosp_atv
FROM proprietarios p
JOIN hospedagens h 
ON p.proprietario_id = h.proprietario_id
WHERE h.ativo = 1
GROUP BY p.nome
ORDER BY total_hosp_atv DESC
LIMIT 10;

SELECT p.nome AS nome_proprietario,
COUNT(h.hospedagem_id) AS total_hosp_atv
FROM hospedagens h
JOIN proprietarios p 
ON p.proprietario_id = h.proprietario_id
WHERE h.ativo = 1
GROUP BY p.nome
ORDER BY total_hosp_atv DESC
LIMIT 10;

/*Encontrar as propriedades inativas 
para entender por que 
estão com propriedades sem atividade*/
SELECT p.nome AS nome_proprietario,
COUNT(h.hospedagem_id) AS total_hosp_atv
FROM hospedagens h JOIN proprietarios p 
ON p.proprietario_id = h.proprietario_id
WHERE h.ativo = 0
GROUP BY p.nome
ORDER BY total_hosp_atv DESC
LIMIT 10;

/*Consulte os meses com maior e menor demanda
de aluguéis*/
SELECT YEAR(data_inicio) AS ano,
MONTH(data_inicio) AS mes,
COUNT(*) total_alugueis
FROM alugueis
GROUP BY ano, mes
ORDER BY total_alugueis desc;


KLAY SOARES DA SILVA <klay.silva@escola.pr.gov.br>
seg., 16 de nov., 21:27 (há 10 dias)
para mim

Realizem uma pesquisa sobre os seguintes comandos SQL:
WHERE e seu uso com AND e OR; 
GROUP BY e ORDER BY; 
alias; 
COUNT( ) e AVG( ); 
.
WHERE e seu uso com AND e OR; 
A cláusula where SQL é utilizada para filtrar registros em uma tabela, permitindo que retorne apenas as linhas que atendem a uma condição específica.
 Quando combinada com os operadores lógicos AND e OR, ela se torna uma ferramenta poderosa para criar filtros complexos e precisos
 
1. O Comando WHERE
A cláusula WHERE funciona como um "filtro de linhas". Ela avalia cada linha da tabela com base em uma condição. Se a condição for verdadeira(TRUE), a linha é incluída no resultado; se for falsa (FALSE) ou desconhecida (NULL), a linha é descartada.
2. O Operador AND (E)
O operador AND é utilizado quando todas as condições separadas por ele devem ser verdadeiras ao mesmo mesmo tempo para que a linha seja exibida.
Exemplo Prático: Imagine uma tabela chamada Clientes. Queremos encontrar clientes que moram em "São Paulo" E que têm mais de 30 anos.
SELECT nome, cidade
FROM Clientes
WHERE cidade = 'São Paulo' OR cidade = 'Rio de Janeiro';
3. O Operador OR (OU)
O operador OR é utilizado quando pelo menos uma das condições separadas por ele deve ser verdadeira para que a linha seja exibida.
Exemplo Prático: Queremos encontrar clientes que moram em "São Paulo" OU que moram no "Rio de Janeiro".
SELECT nome, cidade
FROM Clientes
WHERE cidade = 'São Paulo' OR cidade = 'Rio de Janeiro';
4. Combinando AND e OR (Uso de Parênteses)
Quando misturamos AND e OR na mesma consulta, a ordem de avaliação importa. O SQL sempre avalia o AND antes do OR (regra de precedência). Para evitar resultados errados, devemos usar parênteses para definir explicitamente a ordem desejada
Exemplo Prático: SELECT nome_produto, categoria, quantidade
FROM Produtos
WHERE quantidade > 0 AND (categoria = 'Eletrônicos' OR categoria = 'Eletrodomésticos');
Queremos listar os produtos que estão no estoque (quantidade > 0) E que pe
Precedência de Operadores: O operador AND tem prioridade sobre o OR. Sempre use parênteses () para agrupar as condições do OR quando usá-los juntos.
Sensibilidade a maiúsculas/minúsculas (Case Sensitivity): Dependendo do banco de dados (como PostgreSQL), 'São Paulo' e 'são paulo' podem ser tratados como valores diferentes.
Performance: Filtros no WHERE ajudam o banco de dados a processar menos informações, tornando as consultas mais rápidas. No entanto, o uso excessivo de OR em tabelas gigantescas pode, às vezes, deixar a consulta mais lenta se não houver índices adequados.
Valores Nulos (NULL): O WHERE não consegue filtrar valores NULL usando = ou !=. Para isso, deve-se usar IS NULL ou IS NOT NULL.
rtencem à categoria 'Eletrônicos' OU 'Eletrodomésticos'.
1. O Comando GROUP BY (Agrupamento)
O GROUP BY é utilizado para agrupar linhas que possuem os mesmos valores em colunas específicas. Ele é quase sempre utilizado em conjunto com funções de agregação (como COUNT, SUM, AVG, MAX, MIN) para resumir grandes volumes de dados.
📌 Pontos Importantes:
Agregação Obrigatória: Se você selecionar uma coluna que não está no GROUP BY, você deve obrigatoriamente usar uma função de agregação nela.
Filtragem Especial (HAVING): Para filtrar os resultados de um agrupamento, não podemos usar o WHERE. Devemos usar a cláusula HAVING.
Redução de Linhas: O resultado final terá apenas uma linha para cada grupo de valores distintos.
 Exemplo Prático 1:
Imagine uma tabela chamada vendas com as colunas id_vendedor, data e valor. Queremos saber o total vendido por cada vendedor.
SELECT id_vendedor, SUM(valor) AS total_vendas
FROM vendas
GROUP BY id_vendedor;
Exemplo Prático 2 (Com Filtro HAVING):
Queremos ver apenas os vendedores que venderam mais de R$ 5.000 no total.
SELECT id_vendedor, SUM(valor) AS total_vendas
FROM vendas
GROUP BY id_vendedor
HAVING SUM(valor) > 5000;
2. O Comando ORDER BY (Ordenação)
O ORDER BY é utilizado para classificar e ordenar o resultado de uma consulta. Ele não altera os dados e nem agrupa linhas; apenas define a ordem visual em que os registros aparecem.
 Pontos Importantes:
Direção da Ordem: Pode ordenar de forma crescente (ASC, que é o padrão caso você não digite nada) ou decrescente (DESC).
Múltiplas Colunas: Você pode ordenar por mais de uma coluna. O SQL ordenará pela primeira e, em caso de empate, usará a segunda para desempatar.
Posição na Query: O ORDER BY é quase sempre a última cláusula a ser escrita em uma consulta SQL.
Exemplo Prático 1 (Ordem Crescente - Padrão):
Listar todos os produtos da tabela produtos do mais barato para o mais caro.
SELECT nome_produto, preco
FROM produtos
ORDER BY preco ASC; -- O "ASC" é opcional
Exemplo Prático 2 (Múltiplas Colunas e Ordem Decrescente):
Listar clientes ordenados pelo estado (em ordem alfabética) e, dentro do mesmo estado, pelos que têm o maior saldo_conta primeiro.
SELECT nome_cliente, estado, saldo_conta
FROM clientes
ORDER BY estado ASC, saldo_conta DESC;
Combinando GROUP BY e ORDER BY
É muito comum (e útil) utilizar ambos os comandos na mesma consulta para agrupar os dados e, em seguida, ordenar o resumo gerado.
⚠️Regra de Ouro da Sintaxe (A Ordem Importa!):
A estrutura correta do SQL exige que os comandos sigam esta ordem exata:
SELECT
FROM
WHERE
GROUP BY
HAVING
ORDER BY
xemplo Prático Combinado:
Queremos saber o faturamento total por categoria de produto, mas queremos ver o resultado listado da categoria mais lucrativa para a menos lucrativa (ordem decrescente).
SELECT categoria, SUM(preco * quantidade) AS faturamento_total
FROM vendas_produtos
GROUP BY categoria
ORDER BY faturamento_total DESC;
Característica	GROUP BY	ORDER BY
Função Principal	Agrupar linhas iguais e resumir dados.	Mudar a ordem de exibição dos registros.
Altera o nº de linhas?	Sim, reduz as linhas a valores únicos por grupo.	Não, mantém exatamente o mesmo número de linhas.
Uso de Funções	Geralmente exige SUM, COUNT, AVG, etc.	Não exige funções de agregação.
Palavras-chave extra	HAVING (para filtrar os grupos).	ASC (crescente) e DESC (decrescente).

O comando alias é uma ferramenta poderosa disponível em sistemas Unix-like (como Linux e macOS) utilizada para criar atalhos personalizados para comandos longos, complexos ou frequentemente utilizados. Ele funciona como um substituto de texto no terminal: quando você digita o nome do alias, o shell o expande para o comando completo associado.
Exemplos Práticos de alias
Para criar um alias temporário (válido apenas para a sessão atual do terminal), utilize a sintaxe: alias nome_do_atalho='comando original'.
1. Atalhos para comandos frequentes ou longos
Atualizar o sistema (Ubuntu/Debian) com um único comando bash
alias update='sudo apt update && sudo apt upgrade -y'
Ir direto para a pasta de um projeto específico:
bash

alias myproject='cd /var/www/html/meu-projeto-incrivel/src'

2. Evitar erros de digitação comuns (Typos)
Corrigir o comando clear digitado errado:
bash
alias clera='clear'
alias c='clear'
3. Adicionar segurança a comandos perigosos
Forçar o terminal a pedir confirmação antes de apagar ou mover arquivos:
bash
alias rm='rm -i'
alias mv='mv -i'
alias cp='cp -i'

4. Melhorar a visualização de saídas
Listar arquivos em formato de lista, com detalhes, tamanho legível (KB/MB) e coloridos:
bash
alias ll='ls -la --color=auto'

As funções COUNT() e AVG() são duas das funções de agregação mais utilizadas na linguagem SQL para resumir e analisar dados estruturados.
1. A Função COUNT()
A função COUNT() é utilizada para contar o número de linhas que atendem a um critério específico em uma consulta.
Contar todas as linhas de uma tabela:
sql
SELECT COUNT(*) FROM funcionarios;

retorna o total de registros na tabela de funcionários, independentemente de valores nulos.
Contar apenas registros com valores válidos em uma coluna:
sql
SELECT COUNT(telefone) FROM funcionarios;

Retorna a quantidade de funcionários que possuem telefone cadastrado (ignora os campos nulos).
Contar valores únicos (sem repetição):
sql
SELECT COUNT(DISTINCT departamento) FROM funcionarios;
Retorna a quantidade de departamentos diferentes existentes na empresa.
Pontos Importantes sobre COUNT():
Comportamento com Nulos (NULL): O COUNT(*) inclui linhas com valores nulos ou duplicados. Já o COUNT(nome_da_coluna) ignora linhas onde o valor daquela coluna específica seja NULL.
Desempenho: Para contar o total de registros de uma tabela, o COUNT(*) é a forma padrão e otimizada pela maioria dos sistemas de banco de dado.

Retorna a média salarial de todos os funcionários da empresa.
Calcular a média filtrando por uma condição:
sql
SELECT AVG(salario) FROM funcionarios WHERE departamento = 'TI';

Retorna a média salarial apenas dos funcionários que trabalham no departamento de TI.
Pontos Importantes sobre AVG():
Apenas para Números: O AVG() só pode ser aplicado em colunas com tipos de dados numéricos (como INT, FLOAT, DECIMAL).
Tentar usá-lo em textos (VARCHAR) ou datas gerará um erro.
Tratamento de Nulos: A função desconsidera completamente as linhas com valores NULL no cálculo da média. Ela soma os valores válidos e divide apenas pela quantidade de linhas que possuíam dados (não divide pelo total de linhas da tabela).

O comando JOIN no SQL é utilizado para combinar dados de duas ou mais tabelas com base em uma coluna relacionada entre elas
uso do JOIN; Deve conter exemplos e os pontos importantes sobre os comandos apresentados. Pode ser realizado no docs, word, etc    
O comando JOIN no SQL é utilizado para combinar dados de duas ou mais tabelas com base em uma coluna relacionada entre elas.
Abaixo, apresento um guia estruturado com os principais tipos de JOIN, exemplos práticos e pontos importantes que você pode copiar e colar diretamente no Google Docs, Microsoft Word ou usar como material de estudo.
Tabelas de Exemplo
Para os exemplos abaixo, imagine que temos duas tabelas em nosso banco de dados:
Tabela: Clientes
id_cliente
nome_cliente
1	Ana
2	Bruno
3	Carlos
Tabela: Pedidos
id_pedido	id_cliente	produto
101	1	Notebook
102	2	Smartphone
103	5	Teclado (ID 5 não existe na tabela Clientes)
1. INNER JOIN
Retorna apenas os registros que possuem correspondência em ambas as tabelas. Se uma linha não encontrar par na outra tabela, ela é descartada do resultado.
Exemplo: Queremos ver apenas os clientes que fizeram pedidos e quais produtos compraram.
sql
SELECT Clientes.nome_cliente, Pedidos.produto
FROM Clientes
INNER JOIN Pedidos ON Clientes.id_cliente = Pedidos.id_cliente;

Resultado:
nome_cliente	produto
Ana	Notebook
Bruno	Smartphone
2. LEFT JOIN (ou LEFT OUTER JOIN)
Retorna todos os registros da tabela da esquerda (primeira tabela mencionada) e os registros correspondentes da tabela da direita. Se não houver correspondência, o lado direito trará valores NULL.
Exemplo: Queremos listar todos os clientes, inclusive aqueles que ainda não fizeram nenhum pedido.
sql
SELECT Clientes.nome_cliente, Pedidos.produto
FROM Clientes
LEFT JOIN Pedidos ON Clientes.id_cliente = Pedidos.id_cliente;
Resultado:
nome_cliente	produto
Ana	Notebook
Bruno	Smartphone
Carlos	NULL (Não fez pedidos)
3. RIGHT JOIN (ou RIGHT OUTER JOIN)
Funciona ao contrário do Left Join. Retorna todos os registros da tabela da direita (segunda tabela mencionada) e os correspondentes da tabela da esquerda. Se não houver correspondência, o lado esquerdo trará NULL.
Exemplo: Queremos listar todos os pedidos, inclusive aqueles que não possuem um cliente válido cadastrado.
sql
SELECT Clientes.nome_cliente, Pedidos.produto
FROM Clientes
RIGHT JOIN Pedidos ON Clientes.id_cliente = Pedidos.id_cliente;
Resultado:
nome_cliente	produto
Ana	Notebook
Bruno	Smartphone
NULL	Teclado (Cliente ID 5 não existe)
4. FULL JOIN (ou FULL OUTER JOIN)
Retorna todos os registros de ambas as tabelas. Se houver correspondência, ela é exibida; se não houver, o SQL preenche o lado que falta com NULL.
Exemplo: Queremos uma lista completa de todos os clientes e todos os pedidos, sem excluir nada.
sql
SELECT Clientes.nome_cliente, Pedidos.produto
FROM Clientes
FULL JOIN Pedidos ON Clientes.id_cliente = Pedidos.id_cliente;
Resultado:
nome_cliente	produto
Ana	Notebook
Bruno	Smartphone
Carlos	NULL
NULL	Teclado
Pontos Importantes para Lembrar (Checklist)
A Chave Estrangeira (Foreign Key): Para que um JOIN faça sentido e seja eficiente, ele geralmente conecta a Chave Primária de uma tabela à Chave Estrangeira de outra (como o id_cliente usado no exemplo).
Uso de Aliases (Apelidos): Em consultas reais, é boa prática "apelidar" as tabelas para deixar o código mais limpo.
Exemplo: FROM Clientes c INNER JOIN Pedidos p ON c.id_cliente = p.id_cliente.
Atenção ao FULL JOIN: Alguns bancos de dados populares, como o MySQL, não possuem suporte nativo ao comando FULL JOIN. Nesses casos, simula-se o comportamento unindo um LEFT JOIN e um RIGHT JOIN usando o comando UNION.
Performance: Fazer JOIN em tabelas gigantescas sem índices configurados nas colunas de ligação pode deixar o banco de dados extremamente lento. Sempre garanta que as colunas do ON estejam indexadas.


Estrutura (DDL)

• CREATE DATABASE nome_do_banco;: cria um novo banco de dados.
• DROP DATABASE nome_do_banco;: apaga um banco de dados e seus dados.
• CREATE TABLE nome_tabela (...);: cria uma tabela com colunas e restrições (como PRIMARY KEY e AUTO_INCREMENT).
• ALTER TABLE nome_tabela ...;: altera a estrutura da tabela (adiciona, modifica ou remove colunas).
• DROP TABLE nome_tabela;: remove a tabela por completo.
• TRUNCATE TABLE nome_tabela;: apaga todos os registros e reinicia contadores, mantendo a estrutura
