# Trabalho-impressora# 🖨️ Sistema de Controle de Impressora Térmica Elgin

# 📌 Sobre o projeto

Este projeto foi desenvolvido como parte de um trabalho acadêmico de Programação em C, com o objetivo de desenvolver um sistema para controlar uma impressora térmica Elgin, modelos i8 ou i9.

O programa utiliza uma biblioteca DLL disponibilizada pela Elgin para realizar a comunicação com a impressora, permitindo executar diferentes operações por meio de um menu interativo.

O sistema conta com autenticação de usuário, configuração de conexão e funcionalidades de impressão e controle dos recursos da impressora.

# 🎯 Objetivos do projeto

- Desenvolver conhecimentos na linguagem C.
- Trabalhar com funções, variáveis, estruturas condicionais e laços de repetição.
- Realizar comunicação entre um programa em C e uma impressora térmica.
- Utilizar bibliotecas externas (DLL).
- Implementar um sistema com login e menu de opções.

# ⚙️ Funcionalidades

O sistema possui as seguintes funcionalidades:

1. **Configurar conexão:** define o tipo de conexão, modelo da impressora, porta e parâmetros.
2. **Abrir conexão:** estabelece comunicação com a impressora.
3. **Fechar conexão:** encerra a comunicação com a impressora.
4. **Imprimir texto:** permite digitar um texto e definir a quantidade de cópias.
5. **Imprimir QR Code:** gera e imprime um QR Code com o conteúdo informado.
6. **Imprimir código de barras:** permite imprimir códigos de barras.
7. **Imprimir XML SAT:** realiza a impressão de um cupom SAT a partir de um arquivo XML.
8. **Imprimir XML de cancelamento SAT:** realiza a impressão de um documento de cancelamento SAT.
9. **Abrir gaveta Elgin:** aciona a gaveta de dinheiro utilizando o comando específico da Elgin.
10. **Abrir gaveta:** aciona a gaveta utilizando outro comando disponível.
11. **Sinal sonoro:** emite sinais sonoros pela impressora.
0. **Sair:** encerra o programa.

# 🔐 Login de acesso

O programa utiliza autenticação com usuário e senha, permitindo até três tentativas de acesso.

**Credenciais para teste:**

- Usuário: `admin`
- Senha: `1234`

# 🛠️ Tecnologias utilizadas

- Linguagem C
- Biblioteca DLL da Elgin
- Arquivos XML
- Git
- GitHub
- Compilador GCC

# 📂 Estrutura do projeto

|        *Arquivo*         |                            *Descrição*                       |
|  main.c                  |                  Código-fonte principal do programa.         |
|  E1_Impressora01.dll     |    Biblioteca responsável pela comunicação com a impressora. |
|  XMLSAT.xml              |            Arquivo XML de teste para impressão SAT.          |
|  CANC_SAT.xml            |            Arquivo XML de teste para cancelamento SAT.       |
|  .gitignore              |                   Arquivos ignorados pelo Git.               |

# 💻 Requisitos para execução

- Sistema operacional Windows.
- Compilador GCC instalado.
- Impressora térmica Elgin i8 ou i9.
- Cabo USB ou conexão compatível.
- Biblioteca DLL correspondente à arquitetura do compilador.

**Atenção:** a DLL e o compilador precisam possuir a mesma arquitetura:

- 32 bits: utilizar a DLL da pasta `x86`.
- 64 bits: utilizar a DLL da pasta `x64`.

A biblioteca `E1_Impressora01.dll` e os arquivos XML devem estar na pasta de execução do programa.

# ▶️ Como compilar e executar

Abra o terminal na pasta do projeto e execute:

bash
gcc main.c -o impressora.exe


Para executar:

bash
impressora.exe


Antes de testar, ligue a impressora e conecte o cabo USB.

# 📡 Comunicação com a impressora

A comunicação é realizada por meio da biblioteca DLL da Elgin, que disponibiliza funções específicas para controlar os recursos da impressora.

Entre os comandos utilizados estão:

- AbreConexaoImpressora()
- FechaConexaoImpressora()
- ImpressaoTexto()
- ImpressaoQRCode()
- ImpressaoCodigoBarras()
- ImprimeXMLSAT()
- ImprimeXMLCancelamentoSAT()
- AbreGavetaElgin()
- AbreGaveta()
- SinalSonoro()

# 📋 Organização e desenvolvimento

O projeto utiliza funções separadas para cada operação, facilitando a organização e a manutenção do código.

Também são utilizados mecanismos de validação de conexão, tratamento de erros e gerenciamento de memória para os arquivos XML.

# 👨‍💻 Desenvolvedores

- Alexandre Medeiro Borges
- Vitor Aguiar da Silva
  

# 🎓 Finalidade
Projeto acadêmico desenvolvido para a disciplina de Programação em C.

Projeto acadêmico desenvolvido para a disciplina de Programação em C.

