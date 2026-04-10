# PDV-Gold-cell
O PDV-Gold-cell é um sistema de ponto de venda (PDV) desenvolvido com foco no cadastro de produtos, vendedores e no controle de vendas, incluindo a geração de relatórios e um dashboard para análise dos dados.

O projeto foi concebido para atender às necessidades de uma pequena loja de acessórios para celulares, que anteriormente realizava o controle de vendas de forma manual. Com isso, o sistema busca trazer mais organização, agilidade e confiabilidade ao processo de gestão.

Nesta etapa inicial, alguns requisitos mais avançados — como autenticação robusta e restrições de acesso baseadas em diferentes níveis de usuário — foram propositalmente deixados de lado. Isso se deve ao fato de que o sistema será utilizado em um ambiente de administração familiar, sem a presença de múltiplos usuários externos.


## Tecnologias usadas
- Python
- Flask
- SQLite
- bcrypt


## Como rodar o projeto localmente
1. Instale os pré-requisitos:
    Python (versão 3.8 ou superior)
    Git (opcional)
    XAMPP

2. Clone o repositório:

    git clone https://github.com/seu-usuario/seu-repositorio.git
    cd seu-repositorio

3. Crie e ative um ambiente virtual (recomendado):

    python -m venv venv

    Windows:

    venv\Scripts\activate

    Linux/Mac:

    source venv/bin/activate

4. Instale as dependências:
    pip install -r requirements.txt

5. Configure o banco de dados:
    Abra o XAMPP
    Inicie o Apache e o MySQL
    Acesse http://localhost/phpmyadmin
    Crie um banco de dados chamado pdv_gold_cell
    Configure as credenciais no projeto (ex: .env):

DB_HOST=localhost
DB_USER=root
DB_PASSWORD=
DB_NAME=pdv_gold_cell

6. Execute a aplicação:

python app\main.py
Acesse no navegador:

http://localhost:5000
Observações:
Certifique-se de que a porta 5000 está livre
Verifique se o MySQL está em execução
Reinicie a aplicação após alterações no banco

## Observacoes
- Melhorias na autenticacao em andamento (fluxo de admin, validacoes e segregacao de acessos).
- ainda falta melhorias nos relatorios
- falta opcoes para exportar as informaçoes do banco de dados
- falta aba para fechamento de caixa