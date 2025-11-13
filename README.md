#README do Projeto de Conexão com Banco de Dados e Dados do CSV
##Introdução
Este projeto aborda a conexão a um banco de dados Oracle e a estruturação de dados baseando-se em um arquivo CSV. O objetivo é gerenciar e analisar dados agrícolas relevantes, fundamentais para otimizar o processo de irrigação e fertilização.

Conexão com o Banco de Dados Oracle
Detalhes da Conexão
Host: oracle.fiap.com.br
Porta: 1521
Service Name: orcl
Usuário: rm568025
Senha: 050305
Estabelecendo a Conexão
Para conectar ao banco de dados Oracle, utilizamos o oracledb:

DNS de Conexão: Use o DNS na forma host:porta/servicename.
Acesso Autenticado: Credenciais são necessárias para acessar o banco.
Consulta aos Dados: Uma vez conectado, é possível realizar consultas SQL para interagir com os dados.
Dados do CSV
O CSV contém dados agrícolas estruturados de diferentes regiões, fundamentais para a análise de condições do solo e clima.

Estrutura do CSV
As colunas do CSV incluem:

ID: Identificador único para cada entrada de dado.
Region: Área geográfica onde os dados foram coletados.
Crop Type: Tipo de cultura plantada.
Soil Moisture: Nível de umidade do solo.
Soil pH: pH do solo, importante para a saúde da planta.
Temperature: Temperatura ambiente.
Rainfall: Precipitação registrada.
Humidity: Umidade do ar.
Sunlight Hours: Horas de luz solar recebidas.
Irrigation Type: Método de irrigação utilizado.
Fertilizer Type: Tipo de fertilizante aplicado.

![Imagem do WhatsApp de 2025-11-12 à(s) 23 15 03_af4c146f](https://github.com/user-attachments/assets/7d874143-515a-42f0-9855-70a0e30f40ff)

![Imagem do WhatsApp de 2025-11-12 à(s) 23 15 31_1817a3b0](https://github.com/user-attachments/assets/e67bb30a-a328-45df-9441-df503f4aa4a7)

![Imagem do WhatsApp de 2025-11-12 à(s) 23 15 54_e843390e](https://github.com/user-attachments/assets/18096934-bdce-46f7-a7da-42d930edb04d)

![Imagem do WhatsApp de 2025-11-12 à(s) 23 14 06_a14db3a3](https://github.com/user-attachments/assets/c141c87b-c8cc-4811-8772-8518a1610174)


Conclusão
Este projeto visa facilitar a análise de dados agrícolas através de uma conexão eficiente com um banco de dados Oracle e o uso de um CSV bem estruturado. Esses dados são cruciais para otimizar práticas de irrigação e fertilização, promovendo a sustentabilidade e produtividade no agronegócio.
