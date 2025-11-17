# Projeto: Email Automático de Aniversário

Este projeto é um script Python, executado no Google Colab, que verifica uma planilha de contatos e envia automaticamente um email de feliz aniversário (com uma imagem!) para qualquer pessoa que esteja comemorando no dia atual.

## 🚀 Funcionalidades

* Conecta-se a uma Planilha Google para buscar nomes, datas de aniversário e emails.
* Compara a data de aniversário (no formato `DD/MM`) com a data atual.
* Utiliza o **Secrets Manager do Google Colab** para armazenar credenciais de forma segura (o email e a senha de app não ficam expostos no código).
* Envia um email formatado usando SMTP do Gmail para o aniversariante.
* Anexa uma imagem (puxada do Google Drive) ao corpo do email.

## 🛠️ Tecnologias Utilizadas

* **Python**
* **Google Colab**
* **gspread:** Para ler e interagir com as Planilhas Google.
* **pandas:** Para facilitar a manipulação dos dados da planilha.
* **smtplib:** Para o envio dos emails via servidor SMTP.
* **Google Drive:** Para armazenar e buscar a imagem de anexo.

## ⚙️ Configuração e Ambiente

Para rodar este projeto, você precisará configurar algumas coisas no seu ambiente Google.

### 1. Planilha Google

O script espera uma Planilha Google (nomeada `Teste` no código) com a seguinte estrutura de colunas:

| Nome | Data de Aniversário | Email |
| :--- | :--- | :--- |
| Pessoa1 | 25/12 | exemplo@gmail.com |
| Pessoa2 | 30/10 | exemplo2@gmail.com |

*A data de aniversário **deve** estar no formato `DD/MM`.*

### 2. Imagem no Google Drive

O script busca uma imagem do seu Google Drive. Você deve:
1.  Fazer o upload da imagem que deseja enviar (ex: `gato-do-aniversário.webp`).
2.  Ajustar a variável `caminho_imagem` no código para que aponte para o local correto no seu Drive.

### 3. Credenciais Seguras (Secrets do Colab)

Este projeto não armazena senhas no código. Você **deve** usar o "Secrets" do Google Colab (ícone de 🔑 na barra lateral).

Adicione as seguintes chaves:

* **`GMAIL_USER`**: O seu email do Gmail que será usado para enviar as mensagens.
* **`GMAIL_APP_PASS`**: Uma **Senha de App** gerada na sua conta Google.
    * *Importante: Não é a sua senha normal do Gmail.* Você pode gerar uma aqui: [myaccount.google.com/apppasswords](https://myaccount.google.com/apppasswords)

### 4. Permissões

Ao executar o notebook pela primeira vez, o Google Colab pedirá permissão para:
1.  Acessar seu Google Drive (para a imagem).
2.  Acessar suas Planilhas Google (para a lista de contatos).

## 🚀 Como Usar

1.  Faça o download do arquivo `enviarEmail.ipynb`.
2.  Abra o arquivo no [Google Colab](https://colab.research.google.com/).
3.  Configure sua Planilha Google e sua imagem no Drive conforme as instruções acima.
4.  Adicione suas credenciais (`GMAIL_USER` e `GMAIL_APP_PASS`) no "Secrets" do Colab.
5.  Execute as células do notebook na ordem correta.
