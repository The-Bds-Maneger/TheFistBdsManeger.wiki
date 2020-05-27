Bem Vindo!

# P:Como ele funciona?
R: Ele acaba funcionado pelo comandos em sequencias não testado.

como ele erá só para funciona com o ubuntu acabei extendendo para o debian. outros sistema não funciona por causa da propria plataforma não funciona.

# P: Por que foi criado?
R: Ele foi criado para facilitar a instalação do software BDS (Minecraft Bedrock Server - Alpha) no Ubuntu, Debian e Windows. Futuro ele será adicionado outra distros.

Como eu não sou uma pessoa perfeita, esse script pode está um pouco quebrado mas funciona.

Como parte de facilitar ele compre seu papel de ser um script que está sendo muito modificado.

# Explicando cada comando do script
## Debian e ubuntu

`--install`: Ele ira baixa a ultima versão do software do BDS e será descompactado em uma pasta especificada pelo usuario no `PATH_TO_INSTALL` que por padrão fica na pasta `/home/Minecraft/mcpe` ele não contara com o script de facilitação de inicialização so software, para isso você terá que ir para pasta do servidor e executar `LD_LIBRARY_PATH=. ./bedrock_server` como boa parte foi  sudo ou proprio usuario root.

`--update`: Ele fazera o backup do seus mapa e atualizara o software do servidor para o mais recente. **essa opção se encontra desatualizado por enquanto por está corrigindo problemas de instalação e simplificando todos os scripts em um lugar só.**

`--start-file`: Ele criara um script executavel e adicionarar no `/sbin/mcpe-server` e não precissara de fica indo para o diretorio do servidor e executar o comando `LD_LIBRARY_PATH=. ./bedrock_server`, mas precissara executar o `mcpe-server`

`--sistema`: Ele criara outro script na qual o proprio servidor inicie junto com o sistema apos uma reinicialização do sistema ou plataforma hospedada. **Beta ainda**

`--ip`: Ele simplemente mostrara seu ip local e publico.