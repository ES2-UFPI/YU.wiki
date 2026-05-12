# Node.js + Express · PostgreSQL · Prisma 
## 1. Preparação de Ambiente 
Antes de começar, certifique-se que as tecnologias a seguir estão instaladas na sua máquina.

### Node.js
Baixe a versão LTS diretamente na [página de download oficial](https://nodejs.org/pt-br/download). Após a instalação, execute os comandos abaixo no terminal para confirmar se tudo está funcionando:

```bash
node -v 
npm -v
```

### PostgreSQL 
Acesse a [página de download oficial](https://www.enterprisedb.com/downloads/postgres-postgresql-downloads) e escolha a versão compatível com seu sistema operacional. Durante a instalação, mantenha os quatro componentes iniciais selecionados e defina uma senha de fácil memorização (ex: 1234). Utilize a porta padrão 5432, mantenha a localidade como [Default] e, ao finalizar, certifique-se de desmarcar a opção "Launch Stack Builder at exit?".

![gif do instalador do psql](https://github.com/user-attachments/assets/d496bf8c-5d05-4caa-9a03-aeadc38901fa) 

Para verificar se a instalação ocorreu de maneira certa, execute o seguinte comando no terminal:

```bash
psql --version
```

> Se o comando acima não for reconhecido, pode ser necessário adicionar o caminho da pasta bin do PostgreSQL às variáveis de ambiente (PATH) do seu sistema.