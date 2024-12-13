<img src="https://github.com/user-attachments/assets/c34cd21c-f01e-482e-83e5-846a3fe9ce64" alt="chave.jp" width="280"/>

 # Controle de Posse de Chaves
# Levantamento de Requisitos

*CONTROLE DE MUDANÇA DE VERSÃO*
|Versao|Data|Mudança|Responsavel|
|---------|-----|-------|-----------|
|00.01|20/10/2024|Criação da Documentação|Maria Fernanda,Nivia|
|00.02|21/10/2024|Registro dos Requisitos|Maria Fernanda|
|00.03|22/10/2024|Revisão dos Requisitos com Cliente|Maria Fernanda|
|00.04|23/10/2024|Inclusão do Protótipos de interface|Maria Fernanda|
|00.05|24/10/2024|Versão revisada|Maria Fernanda,Franciane,Cruz Sthefanny,kauê,Nivia|

*RESPONSÁVEL*
|Nome|Função|
|------|----------|
|Franciane Pereira|Líder e Back-end|
|Maria Fernanda|Back-end|
|Nivia Léticia|Designer|
|Kauê Rayan|Front-end|
|Cruz Sthefanny|Front-end|

# Sumário
1. Visão Geral do Produto	4
2. Premissas	5
3. Restrições	5
4.  Requisitos Funcionais	5
5. Requisitos Não Funcionais	6
6. Casos De Uso	6
7. Diagrama de Classes	8

# 1. Visão Geral do Produto	
Este documento contém especificação de requisitos para o sistema WEB Controle de Chaves que armazenará dados do usuário em um banco de dados onde apenas os usuários poderão ter acesso.	
### 1. 1. Situação Atual
O controle de chaves é realizado de forma manual, através de registros físicos das informações sobre as chaves, quem retira, a data e horários, nos quais os usuários anotam a retirada e a devolução das chaves. Esse processo apresenta diversos problemas e limitações, como:
*  Maior Risco de extravio: Maior possibilidade de perdas ou erro na devolução das chaves.
*  Falta de rastreabilidade: Dificuldade de identificar com precisão quem retirou e devolveu as chaves.
*  Ineficiente: O processo manual consome tempo e compromete a agilidade.
*  Controle limitado de acesso: Não há como restringir ou auditar de forma eficaz quais usuários têm acesso a determinadas chaves, resultando em  risco de acesso indevido a locais restritos.
### 1. 2.Situação proposta
O sistema WEB, controle de Chaves propõe modernizar e á automatização das chaves, substituindo o processo manual e oferecendo os seguintes requisitos:
* Redução do Risco de Extravio: Digitalização dos registros de retirada e devolução das chaves.
* Rastreabilidade Aprimorada: Identificação precisa de quem retirou é devolveu as chaves.
* Eficiência Operacional: Aumento da agilidade e eficiência no gerenciamento das chaves.
* Controle de Acesso Rigoroso: Apenas usuários cadastrados poderão acessar o sistema.
* Interface Intuitiva: Facilita o uso por administradores é usuários comuns.
* Acessibilidade: Acesso a partir de diversos dispositivos.

# 2.  Premissas
O sistema irá funcionar em um servidor, que gerencia e controla o acesso ao banco de dados logados no sistema.

# 3. Restrições
O sistema não permitirá o acesso por pessoas não cadastradas.

# 4. Requisitos Funcionais
* RF 1: Cadastro de Usuário 
Descrição: Somente o moderador poderá cadastrar os usuários no sistema.
Entrada: Nome do usuário, email e senha.
Processo: O cadastro  no banco de dados.
Saída: Confirmação ou erro.
* RF 2: Modificação de Cadastro de Usuário 
Descrição: O usuário entra com o campo onde ele deseja modificar e o modifica.
Entrada: Campo desejado e o novo dados.
Processo: Atualização do banco de dados.
Saída: Mensagem de confirmação do cadastro caso tenha sido efetuada com sucesso, senão, mensagem de erro:Erro ao atualizar os dados. Verifique se todos os campos foram preenchidos corretamente e tente novamente.
* RF 3: Exclusão do Cadastro de Usuário 
Descrição: O Moderador do site poderá excluir o cadastro dos usuários.
Processo: O sistema verifica se o usuário é cadastrado e se o usuário é excluído.
Saída: Mensagem de confirmação do cadastro caso tenha sido efetuada com sucesso, senão, mensagem de erro: Não foi possível excluir o cadastro. O usuário pode não existir ou já ter sido removido.
# 5. Requisitos Não Funcionais
* RNF 1: Software 
 O banco de dados utilizado será o MySQL, um sistema de gerenciamento de banco de dados relacional amplamente utilizado, robusto e confiável, capaz de armazenar informações sobre usuários, chaves e empréstimos de forma eficiente.
* RNF. 2: Linguagem de Programação
A interface será estruturada com HTML, CSS e JavaScript, enquanto o sistema será desenvolvido em Python, utilizando o Django para integração com o MySQL, proporcionando uma interação eficiente com o banco de dados.
* RNF 3: Hardware 
Servidor: O servidor hospeda o banco de dados MySQL e processará as requisições do sistema. Ele pode estar localizado no Instituto Federal ou em nuvem.
Máquinas Clientes: Os dispositivos dos usuários, como desktops, laptops e dispositivos móveis, serão usados para acessar a aplicação web e realizar as operações.

# 6. Casos De Uso
Ator|Descrição|
|-------|----------|
|Usuário|É o perfil comum de acesso ao sistema; alunos e terceirizados.|
|Servidor|Docentes e Técnicos Administrativos.|
|Vigilantes|Perfil responsável por gerenciar posse das chaves.|
### * Descrições de Casos de Uso
|Caso de uso|Descrição|
|-----------|---------------|
|Solicitar Autorização|Solicitar a Autorização da posse de uma chave.|
|Consultar a posse da chave|Consultar com quem está a chave.|
|Cadastrar posse da chave|Para registrar com quem está a chave.|
|Retirar posse da chave|Registrar a entrega da chave.|
|Manter a chave|Cadastrar e alterar os dados das chaves.|
|Autorizar posse da chave|Autorizar a liberação da chave.|
|Código da chave|Este caso de uso descreve a situação em que um departamento possui um código de chave único para o controle de todas as suas chaves, mas cada sala dentro do departamento tem uma chave diferente.|

# 7. Diagrama de Classes


 


![Diagrama das chaves drawio](https://github.com/user-attachments/assets/a10418f5-71e5-4d93-a113-8ceb19131000)
