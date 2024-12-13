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
|00.05|24/10/2024|Versão revisada|Franciane|

*RESPONSÁVEL*
|Nome|Função|
|------|----------|
|Franciane Pereira|Líder e Back-end|
|Maria Fernanda|Back-end|
|Nivia Léticia|Designer|
|Kauê Rayan|Front-end|
|Cruz Sthefanny|Front-end|
# 1. Visão Geral do Produto	
Este documento contém especificação de requisitos para o sistema WEB Controle de Chaves que armazenará os documentos num banco de dados onde só os usuários poderão ter acesso dos mesmos.	
### 1. 1. Situação Atual
Atualmente, o controle de chaves é realizado de forma manual, através de registros físicos das informações sobre chaves, quem retira,a data e ohorários , nos quais os usuários anotam a retirada e devolução das chaves. Esse processo apresenta diversos problemas e limitações, como:
* Maior Risco de extravio:Maior possibilidade de perdas ou erro na devolução das chaves.
*  Maior Risco de extravio:Maior possibilidade de perdas ou erro na devolução das chaves.
*  Falta de rastreabilidade:Dificuldade de identificar com precisão quem retirou e devolveu as chaves.
*  Ineficiente: O processo manual consome tempo e compromete a agilidade.
*  Controle limitado de acesso:Não há como restringir ou auditar de forma eficaz quais usuários têm acesso a determinadas chaves,resultando em  risco de acesso indevido a locais restritos.
### 1. 2.Situação proposta
O sistema WEB Controle de Chaves propõe modernizar e automatizar o controle de chaves, substituindo o processo manual e oferecendo:
* Redução do Risco de Extravio: Digitalização dos registros de retirada e devolução de chaves.
* Rastreabilidade Aprimorada: Identificação precisa de quem retirou e devolveu as chaves.
* Eficiência Operacional: Aumento da agilidade e eficiência no gerenciamento de chaves.
* Controle de Acesso Rigoroso: Apenas usuários cadastrados poderão acessar o sistema.
* Interface Intuitiva: Facilita o uso por administradores e usuários comuns.
* Acessibilidade: Acesso a partir de diversos dispositivos.

# 2.  Premissas
O sistema opera com uma máquina servidor que gerencia o banco de dados e controla o acesso das máquinas clientes devidamente logados no sistema.

# 3. Restrições
O sistema não permitirá o acesso por pessoas não cadastradas.

# 4. Requisitos Funcionais
* RF 1: Cadastro de Usuário 
Descrição: Somente o moderador poderá cadastrar os usuários no sistema.
Entrada: Nome do usuário, email e senha.
Processo: O cadastro  no banco de dados.
Saída: Confirmação ou erro.

 


