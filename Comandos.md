# Comandos usados

``` bash
# Iniciar projeto
npm init -y

# Instalar as dependencias
npm install commander chalk zod fs-extra
# commander = É biblioteca para criar a CLI.

# chalk = Serve exclusivamente para estilizar o terminal

# zod = É uma biblioteca de declaração e validação de esquemas.

# fs-extra = É uma extensão do módulo fs (File System) nativo do Node. Ele adiciona suporte a Promises (async/await) e métodos utilitários como readJson e writeJson, que facilitam muito a vida.

# Ferramentas de Desenvolvimento
npm install -D typescript @types/node @types/fs-extra ts-node
# typescript = O compilador oficial (tsc). É ele quem checa os erros de tipagem e transforma seu código .ts em .js.

# @types/node e @types/fs-extra= Como muitas bibliotecas são escritas em JavaScript puro, elas não têm "tipos". Esses pacotes fornecem as definições de tipos para que o VS Code saiba te dar o autocompletar e apontar erros.

# ts-node = No dia a dia, é chato ter que compilar para JS toda vez que quiser testar uma mudança. O ts-node permite que você execute arquivos .ts diretamente no terminal, automatizando a compilação na memória.

# Cria o arquivo tsconfig.json
npx tsc --init
```
